# pablocosta.dev

Portfólio editorial de Pablo Costa, com Work, Lab, About e Contact. HTML estático com CSS e JavaScript inline, sem framework, dependências de produção ou build. O playground simula respostas no navegador; não há API real e a correspondência de vagas usa palavras-chave.

## Estrutura

- `index.html`: página principal, estilos, interações e metadados.
- `projects/*/index.html`: estudos de caso estáticos de DentBot, Court Data Pipeline e RAG Interactive.
- `assets/project.css`: estilos compartilhados dos estudos de caso, sem fontes externas.
- `favicon.svg` e `social-card.png`: identidade e imagem social de 1200 × 630.
- `links/index.html`: encaminhamento estático com link de fallback.
- `vercel.json`: redirecionamento permanente de `/links` e `/links/` para `/`.
- `robots.txt` e `sitemap.xml`: rastreamento e URL canônica.
- `.nojekyll`: preservado para compatibilidade com GitHub Pages.

## Execução local

Na raiz, execute `python3 -m http.server 8000` e abra http://localhost:8000. Não é necessário instalar pacotes. Fontes DM Sans e IBM Plex Mono vêm do Google Fonts, com fontes locais de fallback.

## Publicação

O domínio público respondeu com cabeçalhos Vercel em 12/11/2026. Não há workflow de CI nem configuração local que confirme a integração Git, branch de produção ou configurações do painel. No projeto Vercel correspondente, confirme a raiz deste repositório como diretório do site estático, sem build, e publique somente após revisão. `vercel.json` aplica o encaminhamento; o servidor Python local testa apenas o fallback HTML.

O domínio sem `www` respondeu com 307 para `https://www.pablocosta.dev/` em 12/11/2026. Os canonicals, dados estruturados, metadados sociais e sitemap agora usam `www`, acompanhando o destino publicado. No painel Vercel, manter `www` como domínio principal e ajustar o redirecionamento do domínio sem `www` para permanente (301/308), preservando caminhos e parâmetros. Não adicionar um redirecionamento inverso. Após publicar, conferir respostas 200 das quatro URLs do sitemap, encaminhamentos de `/links`, favicon e imagem social. Nenhuma publicação foi realizada nesta tarefa.

## Verificação

Em Chrome headless: larguras 1440, 390 e 320 px sem rolagem horizontal; menu e Escape, notas expansíveis, quatro opções do playground, cópia de JSON, link de salto por teclado, movimento reduzido e conteúdo/navegação sem JavaScript. Sem erros JavaScript. Sintaxe verificada com `node --check`; IDs, âncoras, referências ARIA e JSON-LD conferidos; `git diff --check` passou. Cinco links externos de contato/projetos retornaram HTTP 200 (isso não comprova o conteúdo ou disponibilidade futura).

Pendente: validar prévias nas plataformas após publicação, confirmar configuração de domínio/deploy e atualidade das informações históricas dos projetos. Não há `resume.pdf` nem botão de currículo. A verificação de teclado foi funcional, não uma auditoria completa com leitor de tela.

## SEO e GEO — revisão de 12/11/2026

A home apresenta explicitamente Python, backend e IA aplicada. Os três projetos têm URLs próprias, títulos e descrições específicos, links internos e autoria via JSON-LD. A home usa ProfilePage/Person; os estudos usam Article e o mesmo identificador de autor. As métricas do pipeline preservam seu escopo e não são apresentadas como economia de tempo. Não foram inventados benchmarks, datas de publicação históricas ou resultados de clientes. O inglês foi mantido, assumindo continuidade do público internacional.

Verificação desta revisão: quatro páginas com JSON-LD parseável, IDs únicos, um H1 por página, links internos e âncoras válidos; URLs do sitemap iguais aos canonicals; `git diff --check`. Inspeção visual local em Chrome headless da home em desktop e do estudo DentBot em janela de 600 px. A automação de viewport de 390 px via protocolo do Chrome foi impedida pela restrição de conexão local do ambiente; a captura direta nessa largura ficou recortada e não foi usada como aprovação móvel. Isso não substitui auditoria completa de acessibilidade, Rich Results Test ou medição de Core Web Vitals.

Após publicação: enviar `https://www.pablocosta.dev/sitemap.xml` ao Search Console, inspecionar as quatro URLs e conferir o canonical escolhido pelo Google. Validar a marcação no Rich Results Test e medir desempenho móvel com PageSpeed Insights. Monitorar consultas, impressões, cliques e contatos; indexação e citações por IA não são garantidas. Configuração de conta, verificação de propriedade e analytics não foram realizadas.
