# Descomplicando Soft Skills · Flow Foco

Microsite publicado em https://softskills.flowfoco.com.br (GitHub Pages).

## Arquivos

- `index.html`: a página inteira (HTML, CSS e JavaScript num só arquivo; fontes Poppins e Anton vêm do Google Fonts).
- `og.png`: imagem de prévia (1200×630) usada no WhatsApp, LinkedIn etc.
- `CNAME`: diz ao GitHub Pages qual domínio atende este site. Não apague.

## Publicar no GitHub Pages

1. Crie um repositório (ex.: `softskills-flowfoco`) e envie estes arquivos para a branch `main`
   (no site: **Add file → Upload files**).
2. Em **Settings → Pages**: *Source* = **Deploy from a branch**, branch **main**, pasta **/ (root)**.
3. Em **Custom domain**, confirme `softskills.flowfoco.com.br`.

## DNS (no provedor do domínio flowfoco.com.br)

| Tipo  | Nome        | Valor                   |
|-------|-------------|-------------------------|
| CNAME | `softskills`| `SEU-USUARIO.github.io` |

Troque `SEU-USUARIO` pelo usuário ou organização dona do repositório (sem o nome do repositório).
Depois que o GitHub mostrar o domínio como verificado, marque **Enforce HTTPS**.

Recomendado: verifique o domínio `flowfoco.com.br` em **Settings da conta → Pages → Add a domain**
(um registro TXT). Isso impede que outra conta do GitHub use subdomínios seus.

## Atualizar a página

Edite o `index.html` (ou envie a nova versão por upload) e faça commit na `main`.
O GitHub publica sozinho em cerca de um minuto.
