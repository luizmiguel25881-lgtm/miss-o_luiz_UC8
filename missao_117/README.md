1. Identificação do projeto
Nome do projeto: Mundo Disney (Missão 117)

Nome do aluno: luiz miguel

Data: 20/08/2026

Instituição de ensino:senac

Unidade curricular:desenvolvimento e aplicação mobile

Professor(a): rafaela

2. Sobre o projeto

O Mundo Disney é uma aplicação web responsiva que consome a API pública da Disney para exibir, em forma de cards, os personagens do universo Disney. A aplicação faz requisições HTTP à API, recebe os dados em formato JSON, percorre esse conteúdo com um loop e monta dinamicamente os elementos HTML (imagem e nome) na página — sem a necessidade de cadastrar personagens manualmente ou criar um banco de dados próprio. O objetivo pedagógico é praticar o consumo de APIs externas, a manipulação assíncrona de dados (fetch/JSON) e a construção dinâmica de interfaces com JavaScript puro.

3. Estrutura do projeto
missao_117/
│
├── index.html
├── README.md
├── css/
│      └── style.css
└── js/
        └── script.js

Observação: no enunciado o arquivo de script aparece listado como js/script.css; por se tratar de código JavaScript (responsável pela lógica de requisição e renderização), ele foi criado como js/script.js, que é a extensão correta para esse tipo de arquivo.

4. Tecnologias utilizadas
HTML5 – estruturação da página

CSS3 (Grid Layout, auto-fit, Media Queries) – estilização e responsividade

JavaScript (ES6+) – requisições fetch, manipulação assíncrona (async/await), manipulação do DOM

Google Fonts – fonte "Waiting for the Sunrise" para o título, com visual próximo ao estilo Disney

Disney API (api.disneyapi.dev) – fonte dos dados dos personagens

5. API utilizada

Nome da API: Disney API (https://disneyapi.dev)
Endpoint utilizado: https://api.disneyapi.dev/character?page={pagina}&pageSize=50
Para que foi utilizada: buscar a lista de personagens Disney de forma paginada, 50 por vez, sem necessidade de autenticação.
Informações consumidas: de cada personagem foram utilizados o name (nome) e o imageUrl (imagem). Também foram lidos os campos info.totalPages e info.count, retornados pela API, para controlar a paginação e desabilitar o botão quando não há mais páginas.

6. Como executar o projeto
Baixe ou clone a pasta missao_117 para o seu computador.
Verifique se a estrutura de arquivos (index.html, css/style.css, js/script.js) está preservada.
Abra o arquivo index.html diretamente no navegador (duplo clique) ou, de preferência, sirva a pasta com um servidor local (por exemplo, a extensão Live Server do VS Code) para evitar eventuais bloqueios de CORS no navegador.
Nenhuma instalação de dependências é necessária, pois o projeto usa apenas HTML, CSS e JavaScript puro (sem frameworks) e consome a API diretamente pelo fetch.
Ao abrir a página, os personagens são carregados automaticamente; clique em "Carregar mais" para trazer as próximas páginas.

7. Como funciona a integração

Ao carregar a página, a função iniciar() é executada automaticamente.
Ela chama carregarPagina(1), que solicita a primeira página de personagens.
buscarPersonagens() monta a URL com os parâmetros page e pageSize=50 e faz a requisição com fetch.
A resposta é convertida para JSON com await resposta.json().
O conteúdo recebido é exibido no console com console.log() para análise.
A função renderizarPersonagens() percorre o array data com forEach, criando um card (div) para cada personagem.
Cada card recebe uma tag img (com a imageUrl) e um h2 (com o name), inseridos dentro do container sem apagar os cards já existentes.
atualizarContador() soma a quantidade de personagens recém-carregados ao total e atualiza o texto "X personagens carregados".
Ao clicar em "Carregar mais", paginaAtual é incrementada, o texto "Página N" é atualizado e uma nova requisição é feita para a próxima página.
Quando paginaAtual atinge info.totalPages, o botão é desabilitado, indicando que todos os personagens já foram carregados.

8. Desafios encontrados

Um dos desafios foi manter os personagens já carregados na tela ao clicar em "Carregar mais", em vez de substituí-los. Isso foi resolvido evitando limpar o container a cada nova requisição: os novos cards são apenas adicionados (appendChild) ao final do grid existente, e o contador de personagens é incrementado (somado ao total anterior) em vez de recalculado do zero.

9. Aprendizados

Com este projeto, foi possível praticar o consumo de uma API REST externa usando fetch e async/await, o tratamento de dados em JSON, a criação dinâmica de elementos HTML via JavaScript e o uso do CSS Grid com auto-fit/minmax para construir um layout responsivo sem a necessidade de media queries complexas para cada elemento da grade.