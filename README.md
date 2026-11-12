# pablocosta.dev

Portfólio editorial de Pablo Costa, com Work, Lab, About e Contact. HTML estático com CSS e JavaScript inline, sem framework, dependências de produção ou build. O playground simula respostas no navegador; não há API real e a correspondência de vagas usa palavras-chave.

## Estrutura

- `index.html`: página principal, estilos, interações e metadados.
- `favicon.svg` e `social-card.png`: identidade e imagem social de 1200 × 630.
- `links/index.html`: encaminhamento estático com link de fallback.
- `vercel.json`: redirecionamento permanente de `/links` e `/links/` para `/`.
- `robots.txt` e `sitemap.xml`: rastreamento e URL canônica.
- `.nojekyll`: preservado para compatibilidade com GitHub Pages.

## Execução local

Na raiz, execute `python3 -m http.server 8000` e abra http://localhost:8000. Não é necessário instalar pacotes. Fontes DM Sans e IBM Plex Mono vêm do Google Fonts, com fontes locais de fallback.

## Publicação

O domínio público respondeu com cabeçalhos Vercel em 12/11/2026. Não há workflow de CI nem configuração local que confirme a integração Git, branch de produção ou configurações do painel. No projeto Vercel correspondente, confirme a raiz deste repositório como diretório do site estático, sem build, e publique somente após revisão. `vercel.json` aplica o encaminhamento; o servidor Python local testa apenas o fallback HTML.

O domínio atualmente redireciona de `pablocosta.dev` para `www.pablocosta.dev`. Ajuste o domínio principal no painel para coincidir com o canonical solicitado `https://pablocosta.dev/`, evitando redirecionamento circular. Após publicar, confira os redirecionamentos, sitemap, favicon e imagem social no domínio definitivo. Nenhuma publicação foi realizada nesta tarefa.

## Verificação

Em Chrome headless: larguras 1440, 390 e 320 px sem rolagem horizontal; menu e Escape, notas expansíveis, quatro opções do playground, cópia de JSON, link de salto por teclado, movimento reduzido e conteúdo/navegação sem JavaScript. Sem erros JavaScript. Sintaxe verificada com `node --check`; IDs, âncoras, referências ARIA e JSON-LD conferidos; `git diff --check` passou. Cinco links externos de contato/projetos retornaram HTTP 200 (isso não comprova o conteúdo ou disponibilidade futura).

Pendente: validar prévias nas plataformas após publicação, confirmar configuração de domínio/deploy e atualidade das informações históricas dos projetos. Não há `resume.pdf` nem botão de currículo. A verificação de teclado foi funcional, não uma auditoria completa com leitor de tela.
