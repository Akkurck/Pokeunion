Pokeunion — o site definitivo para sua jornada de Pokémon  Um lugar onde encontrará tudo que precisa para sua jornada em Pokémon, com estética retrô inspirada nos jogos de Nintendo DS, focado em praticidade, consulta de rotas e otimização de equipes. 

Sumário 
• Sobre o Projeto  
• Funcionalidades do MVP (v1.0)  
• Tecnologias Utilizadas  
• Identidade Visual e UI  
• Arquitetura e Estrutura de Pastas  
• Modelagem de Dados e Normalização  
• Níveis de Acesso e Segurança (RBAC)  
• Como Executar o Projeto  
• Roadmap (Versão 2.0)  

Sobre o Projeto 
O Pokeunion foi idealizado para ser o guia definitivo de apoio para jogadores de Pokémon durante suas campanhas nos jogos clássicos e atuais, e, futuramente, no TCG. Diferente de wikis tradicionais que possuem excesso de texto e poluição visual, o sistema foca em entregar uma experiência fluida, ágil e contextualizada ao jogo selecionado pelo usuário. 

Funcionalidades do MVP (v1.0) 
• RF01 – Seleção de Jogo/Região: Filtra todas as informações do sistema com base na versão do jogo escolhida.  

• RF02 – Montador de Times (Team Planner): Permite selecionar e organizar até 6 Pokémon ativos para compor uma equipe.  

• RF04 – Pokédex Integrada: Exibição de atributos base (HP, Attack, Defense, Sp. Atk, Sp. Def, Speed), tipos elementares e descrições.  

• RF05 – Localização de Captura: Exibição detalhada de rotas, métodos (grama, surfe, pesca) e taxas de aparição do Pokémon no jogo selecionado.  

• RC02 – Salvamento de Times na Nuvem: Usuários cadastrados podem salvar, nomear e consultar suas equipes em qualquer dispositivo.   Tecnologias Utilizadas  

Frontend  
• HTML5 & CSS3: Estruturação semântica e estilização customizada.  
• JavaScript (ES6+): Manipulação dinâmica de DOM e consumo de APIs.  
• Google Fonts: Fontes pixeladas (Press Start 2P e Pixelify Sans). 

Backend & Banco de Dados
• Node.js / Python (API REST): Gerenciamento das rotas e regras de negócio.  
• MySQL / PostgreSQL: Banco de dados relacional normalizado.   Integrações Externas  
• PokéAPI: Consumo de dados estáticos oficiais e renderização de sprites pixelados originais, especialmente sobre a quarta e quinta geração de Pokémon.  

Identidade Visual e UI  
O projeto adota uma estética Pixel Art Retrô inspirada na 4ª e 5ª geração de Pokémon (Nintendo DS) e em sites modernks como o Gamedle e Hey! Pikachu.   Paleta de Cores (seguindo a regra 60-30-10)   Função  Nome da Cor  Código Hex  Aplicação   Fundo Neutro (60%)  

Cyan Ice  #E0F2FE  Fundo principal da aplicação   Marca / Dominante (30%)  

Azul Lapras  #2563EB  Cabeçalho, menus e destaques   Ação / Destaque (10%)  Vermelho Pokébola  #DC2626  Botão "Salvar Time", seleções e badges   Bordas / Dark Mode  Azul Noturno  #0F172A  Bordas pixeladas duras (3px) e textos   Cards e Caixas  Branco Puro  #FFFFFF  Janelas de status e caixas de diálogo     Decisão Técnica de UI: Utilização da propriedade CSS image-rendering: pixelated; para manter os sprites dos Pokémon com nitidez clássica, sem borrões dos navegadores modernos.   Arquitetura e Estrutura de Pastas

text  poke-planner-ds/  
├── public/  
│ ├── assets/  
│ │ ├── css/  
│ │ │ └── style.css # Estilos globais e regras Pixel Art  
│ │ └── images/ # Ícones e assets locais  
│ └── index.html # Interface principal  
├── src/  
│ ├── config/  
│ │ └── database.js # Conexão com o banco de dados  
│ ├── controllers/ # Lógica de controle de rotas  
│ ├── models/ # Modelos do banco de dados  
│ ├── routes/ # Definição das rotas da API  
│ └── services/ # Integração com a PokéAPI  
├── .env.example  
├── README.md  
└── package.json  

Roadmap (Versão 2.0 e posteriores) 
​Funcionalidades planejadas para expansões futuras pós-MVP:  ​Módulo TCG: Catálogo de cartas, validador de regras para decks de 60 cartas e simulador de mão inicial.  ​Módulo Pokémon Fusions: Gerador visual de fusões e cálculo de tipos combinados.  ​Simulador de Chefes: Cruzamento automático de fraquezas contra Gym Leaders e Elite Four.  ​Modo Nuzlocke: Gerenciador de encontros por rota e controle de mortes de Pokémon  Modo jornada: Gerenciador de runs dos jogadores, onde poderão organizar suas runs através dele, servindo como um guia visual.   Desenvolvido com muita vontade (muita) e amor.
