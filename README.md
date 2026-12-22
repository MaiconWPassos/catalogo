# Catálogo de produtos

Catálogo de produtos com leitura pública e edição restrita a administrador. O Postgres guarda o estoque. O Redis acelera a leitura e guarda a sessão. Toda alteração fica no histórico.

Este repositório é a porta de entrada do sistema. A API e a interface vivem em repositórios próprios.

## Repositórios

```mermaid
flowchart LR
  catalogo["catalogo<br/>desenho e decisões"]
  api["catalogo-api<br/>API"]
  web["catalogo-web<br/>interface"]

  catalogo --> api
  catalogo --> web
  web -->|"HTTP"| api
```

| Repositório | Papel |
| --- | --- |
| [catalogo-api](https://github.com/MaiconWPassos/catalogo-api) | API do catálogo. Postgres é a fonte da verdade. Redis guarda leituras e sessões. |
| [catalogo-web](https://github.com/MaiconWPassos/catalogo-web) | Interface. Estoque público. Login e área admin em rotas próprias. |
| [catalogo-infra-k8s](https://github.com/MaiconWPassos/catalogo-infra-k8s) | Entrada do cluster e Applications do Argo CD. |
| [catalogo](https://github.com/MaiconWPassos/catalogo) | Este índice. |

## Como o sistema se organiza

```mermaid
flowchart LR
  browser["Navegador"]
  web["Interface"]
  api["API"]
  redis["Redis"]
  pg["Postgres"]

  browser --> web
  browser --> api
  web -->|"lista inicial"| api
  api --> redis
  api --> pg
```

| Peça | Responsabilidade |
| --- | --- |
| Interface | Estoque público, login e edição |
| API | Regra de produto, cache, sessão e histórico |
| Postgres | Catálogo, administradores e histórico |
| Redis | Cache de leitura e sessão `auth:session:<jti>` |

## Exemplo em um cluster real

O desenho abaixo é o recorte de produção deste catálogo. A entrada é HTTPS. Postgres e Redis ficam fora do cluster, em serviço gerenciado, na rede privada. Os pods não recebem senha pelo Git.

```mermaid
flowchart TB
  user["Navegador"]

  subgraph edge["Borda"]
    dns["DNS<br/>app.exemplo.com<br/>api.exemplo.com"]
    gw["Gateway HTTPS :443"]
  end

  subgraph cluster["Cluster Kubernetes"]
    web["Interface<br/>2 a 4 réplicas"]
    api["API<br/>2 a 6 réplicas"]
    migrate["Job de migration"]
    secrets["Secrets vindos do cofre"]
  end

  subgraph data["Rede privada"]
    pg["Postgres gerenciado"]
    redis["Redis gerenciado"]
  end

  user --> dns --> gw
  gw -->|"app.exemplo.com"| web
  gw -->|"api.exemplo.com"| api
  web -->|"Service interno"| api
  migrate --> pg
  api --> pg
  api --> redis
  secrets --> api
  secrets --> migrate
```

| Peça | No cluster real |
| --- | --- |
| Domínio | `https://app.exemplo.com` e `https://api.exemplo.com` |
| Entrada | Gateway com certificado na porta 443. HTTP redireciona para HTTPS |
| Interface | Deployment próprio. O servidor chama a API pelo Service interno. O navegador chama `https://api.exemplo.com` |
| API | 2 a 6 réplicas. Readiness em `/health`. Liveness em `/`. Migration num Job antes das réplicas |
| Postgres | Serviço gerenciado, com backup. Continua sendo a fonte da verdade |
| Redis | Serviço gerenciado. Cache de leitura e sessão |
| Segredos | Cofre da nuvem. O Git guarda só a referência |
| Entrega | CI publica a imagem com o SHA do commit. O Argo CD aplica o Git. O Argo CD não fica público |

Uma leitura pública nesse cluster:

1. O navegador abre `https://app.exemplo.com`.
2. O Gateway entrega o pedido à interface.
3. A interface busca `GET /products` no Service da API.
4. A API tenta o Redis. Se a chave não existe, lê o Postgres, grava o cache e responde com `X-Cache`.

Uma escrita pede login, confere a sessão no Redis, grava no Postgres, registra o histórico e invalida o cache. No cluster real, esse tráfego passa por HTTPS, e a senha do banco vem do cofre.

## Caminho de uma leitura pública

A primeira lista da página `/` é buscada pelo servidor da interface. O navegador depois chama a API de novo para atualizar o catálogo. As duas respostas carregam `X-Cache`.

```mermaid
sequenceDiagram
  participant B as Navegador
  participant W as Interface
  participant A as API
  participant R as Redis
  participant P as Postgres

  B->>W: GET /
  W->>A: GET /products
  A->>R: GET products:list
  alt chave existe
    R-->>A: lista
    A-->>W: 200 X-Cache cache
  else chave ausente
    A->>P: SELECT products
    P-->>A: linhas
    A->>R: SET products:list com TTL
    A-->>W: 200 X-Cache database
  end
  W-->>B: HTML com a lista já renderizada
  B->>A: GET /products
  A-->>B: JSON e X-Cache
```

## Caminho de uma escrita

Criar, alterar ou apagar produto exige Bearer token e sessão viva no Redis. A escrita grava no Postgres e só então apaga as chaves. A próxima leitura reconstrói o cache.

```mermaid
sequenceDiagram
  participant B as Navegador
  participant A as API
  participant R as Redis
  participant P as Postgres

  B->>A: PUT /products/:id com Bearer
  A->>A: descriptografa PASETO v4.local
  A->>R: GET auth:session:jti
  alt sessão ausente
    A-->>B: 401
  else sessão válida
    A->>P: UPDATE products
    A->>P: INSERT product_edit_history
    A->>R: DEL products:list e product:id
    A-->>B: 200
  end
```

## Decisões

### A API é organizada por dependência

```mermaid
flowchart TB
  http["presentation<br/>HTTP, validação, OpenAPI"]
  app["application<br/>casos de uso e cache-aside"]
  domain["domain<br/>entidades e portas"]
  infra["infrastructure<br/>Prisma, Redis, scrypt, PASETO"]

  http --> app
  app --> domain
  infra --> domain
  infra --> app
```

O domínio não conhece Express, Prisma, Redis nem PASETO. Os casos de uso falam só com portas. Trocar o cache ou o banco não reescreve a regra de produto.

### A leitura tenta o Redis primeiro

Um catálogo é lido muito mais do que é alterado. A aplicação decide quando ir ao banco. A lista usa `products:list`. Cada produto usa `product:<id>`. O TTL, 60 segundos por padrão, limita uma chave esquecida. A escrita apaga a chave na hora.

Criar um produto apaga a lista. Atualizar ou remover apaga a lista e o produto.

### Escrita exige sessão

A senha fica com scrypt. O login devolve PASETO `v4.local` e grava `auth:session:<jti>` no Redis. Logout apaga a sessão. Um token bem formado, sem sessão, recebe `401`.

O PASETO `v4.local` criptografa o conteúdo. A sessão existe para o logout e a expiração valerem antes do token vencer.

### Toda edição deixa rastro

`PUT /products/:id` grava `product_edit_history` com o estado anterior, o estado novo e o administrador. A consulta do histórico também exige login.

### A interface separa leitura pública e edição

`/` é público e a primeira lista já vem do servidor. `/login` autentica. `/admin` edita e mostra o histórico.

## Como subir

1. Na API, `docker compose up --build`. A API fica em `http://localhost:3000`.
2. Na interface, `npm install` e `npm run dev`. A tela fica em `http://localhost:4321`.

O administrador inicial é `admin` / `admin123`.

## Como ler o código

1. Este README.
2. Na API, uma escrita: rota, caso de uso, porta, Prisma, invalidação e histórico.
3. Um login: hash, PASETO, sessão e o middleware da escrita.
4. Na interface, `/`, `/login` e `/admin`, e o `X-Cache` da lista.
