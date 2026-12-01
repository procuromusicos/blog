# blog da procuromusicos.org

Blog de pesquisa da cooperativa de músicos. No ar em https://procuromusicos.github.io/blog/ (depois: blog.procuromusicos.org).

## Escrever e editar com login

1. Entre em https://app.pagescms.org com a conta do GitHub.
2. Na primeira vez, instale o app do Pages CMS na organização `procuromusicos` (só no repositório `blog`).
3. Abra o repositório `procuromusicos/blog` e vá em **Posts**. Salvar publica: cada edição vira um commit e o GitHub Pages refaz o site em cerca de 1 minuto.

Também dá para editar direto no GitHub (botão de lápis em `_posts/`).

- Rascunho: desmarque **Publicado**. Atenção: o repositório é público, então rascunho fica visível no GitHub.
- O texto da lista ("Leia mais") vem do campo **Resumo**.
- Vídeo do YouTube: cole só o ID (o trecho depois de `v=`).

## Domínio próprio (quando existir)

Em `_config.yml`: `url: "https://blog.procuromusicos.org"` e `baseurl: ""`. Criar o arquivo `CNAME` com `blog.procuromusicos.org`, apontar um CNAME `blog` para `procuromusicos.github.io` no DNS, e trocar `output` em `.pages.yml` para `/assets/img`.

Feito com Jekyll (GitHub Pages) e Pages CMS. Tudo aberto.
