# Cache-aside

Este repositório é o índice do estudo. Ele não contém a aplicação. O código, o deploy e a infraestrutura estão em três repositórios separados, e este README explica o desenho, as decisões e o que cada um entrega.

O objetivo foi construir um sistema pequeno o bastante para caber numa conversa de arquitetura, e completo o bastante para mostrar as escolhas que costumam aparecer nessa conversa: limite de domínio, cache, autenticação, auditoria, interface, entrega contínua e GitOps.

## Repositórios

| Repositório | Papel |
| --- | --- |
| [cache-aside-api](https://github.com/MaiconWPassos/cache-aside-api) | API de produtos em Node.js, TypeScript e Express. Postgres é a fonte da verdade. Redis guarda leituras e sessões. |
| [cache-aside-web](https://github.com/MaiconWPassos/cache-aside-web) | Interface em Astro e React. O estoque é público. Login e área admin ficam em rotas próprias. |
| [cache-aside-infra-k8s](https://github.com/MaiconWPassos/cache-aside-infra-k8s) | Entrada do cluster: Envoy Gateway, Gateway API e uma Application do Argo CD por serviço. |
| [cache-aside-pattern](https://github.com/MaiconWPassos/cache-aside-pattern) | Este índice. |

No cluster local, a API responde em `http://api.localhost` e a interface em `http://app.localhost`. Fora do cluster, a API sobe com Docker Compose ou com Node, Postgres e Redis.

## O problema que o desenho resolve

Um catálogo é lido muito mais do que é alterado. Ir ao Postgres em toda leitura funciona, mas desperdiça o banco quando o dado acabou de ser lido. O padrão cache-aside deixa a aplicação decidir:

```
Leitura:  API → Redis → achou? responde
                 └── não achou? lê o Postgres, grava no Redis e responde

Escrita:  API → grava no Postgres → apaga do Redis as chaves afetadas
```

A resposta diz de onde veio o dado no cabeçalho `X-Cache`: `cache` ou `database`. A interface mostra essa origem, então o comportamento do cache fica visível, e não só descrito.

A lista usa a chave `products:list`. Cada produto usa `product:<id>`. As chaves expiram. Uma escrita invalida a lista e o produto alterado, para a próxima leitura não devolver um valor velho.

## Decisões de arquitetura

### A API é organizada por dependência, não por framework

O domínio não conhece Express, Prisma, Redis nem PASETO. Os casos de uso falam só com portas. A infraestrutura implementa essas portas. O HTTP só traduz pedido e resposta. A montagem fica em um container de dependências.

Isso importa porque o cache, o banco e o token podem mudar sem reescrever a regra de produto. Também deixa o teste exercitar a regra sem subir o framework.

### Escrita de produto exige sessão, não só um token

Administradores ficam em `admin_users`. A senha é guardada com scrypt. O login devolve um Bearer PASETO `v4.local`, criptografado, e a sessão correspondente fica no Redis com prazo. Logout apaga a sessão. Um token bem formado, mas sem sessão, não autoriza criar, alterar ou remover produto.

PASETO foi escolhido no lugar de um JWT apenas assinado porque o conteúdo do token não fica legível para quem o intercepta. A sessão no Redis existe para o logout e a expiração valerem de verdade, e não só até o token vencer.

### Toda edição deixa rastro

Atualizar um produto grava `product_edit_history` com o estado anterior, o estado novo e o administrador que editou. A consulta desse histórico também exige login. A área admin mostra quem mudou o quê.

### A interface não mistura leitura pública com edição

O estoque em `/` é público e a primeira lista já vem renderizada pelo servidor. `/login` autentica. `/admin` edita produto e mostra o histórico, e redireciona para o login quando não há sessão. O estado da tela fica no Zustand. As chamadas à API, o cache do cliente e as mutações ficam no React Query.

No cluster, o servidor da interface busca a API pelo endereço interno do Service. O navegador continua chamando `http://api.localhost`, porque é esse o endereço que o computador alcança.

### Cada serviço publica a si mesmo; o cluster só lê o Git

A API e a interface guardam os próprios manifests em `k8s/`. O repositório de infraestrutura guarda o Gateway e uma Application do Argo CD por serviço. O GitHub não acessa o cluster. O Argo CD compara o Git com o cluster e corrige a diferença.

O fluxo de entrega é:

```
push na main → CI testa ou faz o build → publica a imagem no GHCR → grava a tag no Git → Argo CD atualiza o cluster
```

A imagem é marcada com o SHA do commit. O cluster não usa `latest`. Se o pacote do GHCR não estiver público, o CI falha, porque o cluster não conseguiria baixar a imagem.

O Gateway é a única entrada. Cada serviço declara um `HTTPRoute` com o próprio hostname. Só namespace com o label `gateway-access: "true"` pode publicar rota.

## O que foi construído

Na API:

- CRUD de produtos com validação e erros de domínio.
- Cache-aside com Redis e invalidação na escrita.
- Login, sessão e logout de administrador.
- Histórico de edição com o autor.
- Health check de Postgres e Redis, OpenAPI e documentação interativa.
- Testes ao lado de cada módulo, com cobertura exigida de 100% em statements, branches, functions e lines.
- Imagem, migrations, HPA, PDB e rota no Kubernetes.

Na interface:

- Estoque público, tela de login e área admin.
- Layout que empilha no celular e usa duas colunas na área admin em tela larga.
- SSR da primeira lista de produtos.
- Imagem Node e manifests próprios, publicados em `app.localhost`.

Na infraestrutura:

- Envoy Gateway e um Gateway HTTP para `*.localhost`.
- Application raiz que cria as demais a partir de `apps/`.
- Uma Application para a API e outra para a interface, cada uma apontando para o repositório do serviço.

## Como a IA entrou no desenvolvimento

A IA foi usada como par de implementação, não como substituta do critério de aceite. O pedido definia o comportamento. A implementação só era considerada pronta quando o repositório conseguia provar esse comportamento.

Na API, a regra está em [`AGENTS.md`](https://github.com/MaiconWPassos/cache-aside-api/blob/main/AGENTS.md) e vale para qualquer agente, não só para um editor. Antes de encerrar uma alteração, `npm test` precisa manter 100% de cobertura. Se um ramo novo aparece, o teste desse ramo entra junto. O threshold não pode ser baixado para a alteração passar.

A mesma regra fixa o DDD: caso de uso não importa Prisma, Redis ou PASETO. Isso reduz o tipo de atalho que um agente tende a tomar quando o caminho mais curto é importar a infraestrutura direto no caso de uso.

O que a IA acelerou:

- Escrever a primeira versão de casos de uso, adapters, rotas, manifests e telas a partir de um contrato já decidido.
- Repetir o padrão de um serviço no seguinte: CI, imagem, kustomize, HTTPRoute e Application do Argo CD.
- Investigar falha com evidência: cobertura abaixo de 100%, pod sem Secret, imagem que o cluster não conseguia baixar, rota que só respondia pelo Gateway.

O que continuou sendo verificação, e não opinião do modelo:

- A suíte da API falha se a cobertura cair.
- O CI da API sobe Postgres e Redis de verdade antes de publicar.
- O CI confere se a imagem publicada é baixável sem credencial.
- O Argo CD só aplica o que está na `main`. Um ajuste manual no cluster é desfeito.
- A interface foi aberta no navegador: estoque, login, área admin, histórico e o layout em tela estreita e larga.

A divisão de responsabilidade ficou assim: a pessoa escolhe o limite do sistema, o que pode falhar e o que precisa ficar auditável. A IA encurta o caminho até uma implementação que esses limites consigam reprovar.

## Como ler o código

1. Comece por este README e pelo [README da API](https://github.com/MaiconWPassos/cache-aside-api#como-o-cache-funciona), na seção do cache.
2. Na API, siga uma escrita: rota, caso de uso, porta, Prisma, invalidação no Redis e histórico.
3. Siga um login: hash, PASETO, sessão no Redis e o middleware que protege a escrita.
4. Na interface, veja `/`, `/login` e `/admin`, e o cabeçalho `X-Cache` na lista.
5. Na infraestrutura, veja o Gateway, a Application e o `HTTPRoute` de cada serviço.

## Limites conscientes

Este é um estudo, não um sistema de produção. O Gateway local atende HTTP em `*.localhost`. Os segredos de exemplo servem para subir o ambiente. Em produção, a entrada seria HTTPS, os segredos viriam de um cofre, e o Argo CD não ficaria exposto. Essas lacunas estão documentadas no repositório de infraestrutura para a conversa não tratar o cluster local como se já fosse o desenho final.
