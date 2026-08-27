# 10 aplicações divertidas no GitHub que usam APIs

Seleção de projetos open source com código disponível no GitHub e uma demonstração publicada.

> **Observação:** o deploy mostra a aplicação pronta. Para executar alguns projetos localmente, pode ser necessário criar uma chave gratuita para a API indicada.

## 1. Pokédex

| Campo | Informação |
|---|---|
| **Aplicação** | Pokédex |
| **Categoria** | Jogos, Pokémon e colecionáveis |
| **GitHub** | [Franklyn-R-Silva/Pokedex](https://github.com/Franklyn-R-Silva/Pokedex) |
| **Deploy** | [pokedex.devfrs.com](https://pokedex.devfrs.com/) |
| **API principal** | [PokéAPI](https://pokeapi.co/docs/v2) |
| **Outras APIs** | [Pokémon TCG API](https://docs.pokemontcg.io/) para cartas e preços; MyMemory para tradução |
| **Exemplo de endpoint** | `GET https://pokeapi.co/api/v2/pokemon/pikachu` |
| **Autenticação** | A PokéAPI não exige chave. A chave da Pokémon TCG API é opcional, mas aumenta o limite de requisições. |
| **O que o site faz** | Permite procurar os 1.025 Pokémon, consultar tipos, atributos, habilidades, evoluções, movimentos e sprites. Também possui comparação, favoritos, cartas TCG, construtor de baralho e um minijogo de batalha. |
| **Como a API é usada** | A PokéAPI entrega os dados e imagens de cada Pokémon em JSON. O frontend combina várias respostas, como `pokemon`, `pokemon-species` e `evolution-chain`, para montar uma ficha completa. |
| **Tecnologias** | React 19, TypeScript, Vite, PWA, Vitest e Playwright |
| **Por que é interessante** | É um exemplo completo de como transformar uma API simples em uma experiência rica, com busca, filtros, gráficos, jogos e funcionamento offline. |

## 2. Astronomer

| Campo | Informação |
|---|---|
| **Aplicação** | Astronomer |
| **Categoria** | Astronomia e exploração espacial |
| **GitHub** | [GuildMasterDev/Astronomer](https://github.com/GuildMasterDev/Astronomer) |
| **Deploy** | [guildmasterdev.github.io/Astronomer](https://guildmasterdev.github.io/Astronomer/) |
| **APIs principais** | [NASA Open APIs](https://api.nasa.gov/), NASA Image and Video Library, NASA EPIC, JPL Horizons, Where The ISS At e NASA Exoplanet Archive |
| **Exemplo de endpoint** | `GET https://api.nasa.gov/planetary/apod?api_key=DEMO_KEY` |
| **Autenticação** | A APOD e a EPIC aceitam a chave compartilhada `DEMO_KEY`, que tem limite baixo. Uma chave pessoal gratuita da NASA pode ser configurada no site. |
| **O que o site faz** | Exibe a imagem astronômica do dia, permite pesquisar a biblioteca de mídia da NASA, observar imagens da Terra, acompanhar a ISS, descobrir o que o Hubble registrou em um aniversário e planejar observações noturnas. |
| **Como as APIs são usadas** | Cada serviço fornece uma parte da experiência: imagens e explicações da APOD, fotografias da Terra pela EPIC, dados orbitais da ISS e catálogos de exoplanetas. |
| **Tecnologias** | TypeScript, JavaScript, HTML, CSS, Vite e Electron |
| **Por que é interessante** | Reúne diversas APIs científicas em um único aplicativo web e desktop, com recursos que vão de belas imagens a planejamento astronômico baseado em localização. |

## 3. Weather App

| Campo | Informação |
|---|---|
| **Aplicação** | Weather App |
| **Categoria** | Clima e previsão do tempo |
| **GitHub** | [vanshikachilkoti/Weather-App](https://github.com/vanshikachilkoti/Weather-App) |
| **Deploy** | [vanshikachilkoti.github.io/Weather-App](https://vanshikachilkoti.github.io/Weather-App/) |
| **API** | [OpenWeather API](https://openweathermap.org/api) |
| **Exemplos de endpoint** | `GET /data/2.5/weather?q=Sao%20Paulo&appid=SUA_CHAVE` e `GET /data/2.5/forecast?q=Sao%20Paulo&appid=SUA_CHAVE` |
| **Autenticação** | Exige uma API key da OpenWeather. Há um plano gratuito para desenvolvimento. |
| **O que o site faz** | Pesquisa uma cidade e mostra temperatura, condição atual e previsão para cinco dias. Também oferece modo claro/escuro e alternância entre Celsius e Fahrenheit. |
| **Como a API é usada** | O endpoint de clima atual retorna temperatura, umidade, vento e descrição do tempo. O endpoint de forecast retorna medições futuras que o site organiza em uma previsão resumida. |
| **Tecnologias** | HTML, CSS e JavaScript |
| **Por que é interessante** | É um projeto pequeno e didático para aprender requisições assíncronas, formulários de busca, tratamento de JSON e atualização da interface. |

## 4. Movee

| Campo | Informação |
|---|---|
| **Aplicação** | Movee |
| **Categoria** | Filmes e entretenimento |
| **GitHub** | [Annisaard/movee-react](https://github.com/Annisaard/movee-react) |
| **Deploy** | [movee-react-app.vercel.app](https://movee-react-app.vercel.app/) |
| **API** | [The Movie Database (TMDB) API](https://developer.themoviedb.org/docs/getting-started) |
| **Exemplos de endpoint** | `GET /3/movie/now_playing`, `GET /3/movie/popular` e `GET /3/movie/{movie_id}` |
| **Autenticação** | Exige uma chave da API ou um token de leitura do TMDB. |
| **O que o site faz** | Apresenta filmes em cartaz e populares, abre uma página de detalhes e permite guardar títulos favoritos. A interface inclui rotas, tema escuro e layout responsivo. |
| **Como a API é usada** | O TMDB fornece títulos, sinopses, datas, notas, pôsteres e imagens. O aplicativo transforma as listas e os detalhes retornados pela API em cards e páginas navegáveis. |
| **Tecnologias** | React, Redux, React Router, Tailwind CSS e JavaScript |
| **Por que é interessante** | Demonstra consumo de uma API com imagens, paginação e diferentes endpoints, além de gerenciamento de estado para favoritos. |

## 5. World Ranks

| Campo | Informação |
|---|---|
| **Aplicação** | World Ranks |
| **Categoria** | Geografia e dados mundiais |
| **GitHub** | [Nimus-oes/react-world-ranks](https://github.com/Nimus-oes/react-world-ranks) |
| **Deploy** | [nimus-oes.github.io/react-world-ranks](https://nimus-oes.github.io/react-world-ranks/) |
| **API** | [REST Countries](https://restcountries.com/) |
| **Exemplo de endpoint** | `GET https://restcountries.com/v3.1/all?fields=name,cca2,region,area,population,flags` |
| **Autenticação** | Não exige chave. |
| **O que o site faz** | Exibe países em uma tabela pesquisável e permite ordenar e filtrar por continente, independência e participação na ONU. A interface e os nomes podem ser localizados em mais de um idioma. |
| **Como a API é usada** | A REST Countries retorna nomes, bandeiras, população, área, região, traduções e status políticos. O aplicativo filtra e ordena esses dados no navegador. |
| **Tecnologias** | React 19, TypeScript, Vite, TanStack Query, i18next, Radix UI e CSS Modules |
| **Por que é interessante** | Mostra como construir busca, ordenação, filtros combinados, cache de requisições e internacionalização sobre uma API pública sem autenticação. |

## 6. QuizApp

| Campo | Informação |
|---|---|
| **Aplicação** | QuizApp |
| **Categoria** | Jogos, quiz e conhecimentos gerais |
| **GitHub** | [SafdarJamal/quiz-app](https://github.com/SafdarJamal/quiz-app) |
| **Deploy** | [safdarjamal.github.io/quiz-app](https://safdarjamal.github.io/quiz-app/) |
| **API** | [Open Trivia Database](https://opentdb.com/api_config.php) |
| **Exemplo de endpoint** | `GET https://opentdb.com/api.php?amount=10&category=18&difficulty=medium&type=multiple` |
| **Autenticação** | Não exige chave. A API também oferece tokens de sessão opcionais para evitar perguntas repetidas. |
| **O que o site faz** | Cria partidas de perguntas e respostas personalizadas. O jogador escolhe quantidade de perguntas, categoria, dificuldade e tipo, responde no navegador e recebe a pontuação final. |
| **Como a API é usada** | Os parâmetros enviados na URL definem o quiz. A resposta JSON inclui enunciado, alternativa correta e alternativas incorretas, que o aplicativo embaralha e apresenta ao jogador. |
| **Tecnologias** | React, JavaScript, Semantic UI e PWA |
| **Por que é interessante** | A mesma API consegue gerar muitas experiências diferentes apenas alterando query parameters, sendo ótima para praticar estado, placar e fluxo de jogo. |

## 7. Yummy

| Campo | Informação |
|---|---|
| **Aplicação** | Yummy |
| **Categoria** | Comida e receitas |
| **GitHub** | [OmarrSakr/Yummy-Site](https://github.com/OmarrSakr/Yummy-Site) |
| **Deploy** | [omarrsakr.github.io/Yummy-Site](https://omarrsakr.github.io/Yummy-Site/) |
| **API** | [TheMealDB](https://www.themealdb.com/api.php) |
| **Exemplos de endpoint** | `GET https://www.themealdb.com/api/json/v1/1/search.php?s=Arrabiata` e `GET .../filter.php?a=Canadian` |
| **Autenticação** | A chave de teste `1`, presente na URL, pode ser usada para desenvolvimento e fins educacionais. Recursos comerciais exigem uma chave apropriada. |
| **O que o site faz** | Permite descobrir receitas por nome, primeira letra, categoria, área culinária ou ingrediente. Cada prato possui foto, ingredientes, instruções e, quando disponível, vídeo. |
| **Como a API é usada** | TheMealDB fornece catálogos e filtros, além dos detalhes completos de cada receita. O site encadeia essas consultas para navegar da categoria até a página do prato. |
| **Tecnologias** | HTML, CSS, JavaScript, jQuery e Bootstrap |
| **Por que é interessante** | Explora vários formatos de busca de uma mesma API e mostra como criar navegação por categorias e detalhes sem precisar de um backend próprio. |

## 8. FX Currency Checker

| Campo | Informação |
|---|---|
| **Aplicação** | FX Currency Checker |
| **Categoria** | Câmbio e visualização de dados |
| **GitHub** | [Joseph-Abdullaah/FX-currency-converter](https://github.com/Joseph-Abdullaah/FX-currency-converter) |
| **Deploy** | [fx-currency-converter.vercel.app](https://fx-currency-converter.vercel.app/) |
| **API** | [Frankfurter API](https://frankfurter.dev/), com taxas de referência do Banco Central Europeu |
| **Exemplos de endpoint** | `GET https://api.frankfurter.dev/v1/latest?base=USD&symbols=EUR,BRL` e `GET /v1/2026-01-01..2026-08-26?base=USD&symbols=BRL` |
| **Autenticação** | Gratuita e sem chave. |
| **O que o site faz** | Converte moedas, compara várias divisas, exibe um ticker de mercado e gráficos históricos, salva pares favoritos e exporta um registro de conversões em CSV ou JSON. |
| **Como a API é usada** | O endpoint `latest` fornece a taxa mais recente; consultas por data ou intervalo alimentam os gráficos e permitem calcular variações. O site mantém preferências e histórico localmente. |
| **Tecnologias** | Next.js 16, React 19, TypeScript, Tailwind CSS, TanStack Query, Zustand e shadcn/ui |
| **Por que é interessante** | Vai além de um conversor básico e demonstra cache de dados remotos, séries temporais, gráficos, atalhos de teclado e exportação de arquivos. |

## 9. GitHub Profile Finder

| Campo | Informação |
|---|---|
| **Aplicação** | GitHub Profile Finder |
| **Categoria** | Desenvolvimento e busca de perfis |
| **GitHub** | [mohamedhany01/github-profile-finder](https://github.com/mohamedhany01/github-profile-finder) |
| **Deploy** | [github-profile-finder-11188.netlify.app](https://github-profile-finder-11188.netlify.app/) |
| **API** | [GitHub REST API](https://docs.github.com/en/rest/users/users?apiVersion=2022-11-28#get-a-user) |
| **Exemplos de endpoint** | `GET https://api.github.com/users/octocat` e `GET https://api.github.com/users/octocat/repos` |
| **Autenticação** | Dados públicos podem ser consultados sem token, mas com limite menor. Um token aumenta o limite e é necessário para recursos privados. |
| **O que o site faz** | Busca um usuário pelo login e mostra avatar, biografia, números do perfil e repositórios sem recarregar a página. Também trata o caso de usuário inexistente. |
| **Como a API é usada** | Uma consulta obtém o perfil e outra recupera seus repositórios. O React recebe o JSON e atualiza a interface usando AJAX/Axios. |
| **Tecnologias** | React 17, JavaScript, Axios, Sass, Webpack e Babel |
| **Por que é interessante** | É um exemplo direto de busca por texto, requisições dependentes, estados de carregamento/erro e renderização de dados de uma API muito usada por desenvolvedores. |

## 10. Transiter

| Campo | Informação |
|---|---|
| **Aplicação** | Transiter |
| **Categoria** | Transporte público em tempo real |
| **GitHub** | [jamespfennell/transiter](https://github.com/jamespfennell/transiter) |
| **Deploy** | [demo.transiter.dev](https://demo.transiter.dev/) |
| **API** | [Transiter REST API e documentação](https://docs.transiter.dev/) |
| **Exemplo de endpoint** | `GET https://demo.transiter.dev/systems/us-ny-subway/stops/D15` |
| **Autenticação** | O servidor público de demonstração pode ser consultado sem chave; ele é oferecido em regime de melhor esforço. Uma instalação própria fica sob controle do operador. |
| **O que o site faz** | Oferece uma interface navegável para sistemas, linhas, estações, viagens e veículos de transporte. O demo inclui, por exemplo, dados do metrô de Nova York. |
| **Como a API funciona** | O Transiter importa feeds GTFS estáticos e GTFS Realtime de agências de transporte, combina os dados e os expõe como REST. A resposta de uma estação pode trazer coordenadas, próximos veículos e horários previstos de chegada/partida. |
| **Tecnologias** | Go, PostgreSQL/PostGIS, gRPC, Protocol Buffers e REST |
| **Por que é interessante** | Além de ser uma aplicação, é a própria API que outros projetos podem consumir. É um caso real de normalização e distribuição de dados em tempo real. |
