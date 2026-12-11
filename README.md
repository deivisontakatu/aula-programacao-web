# Programação Web — Material Didático Aberto

Repositório educacional independente dedicado ao ensino e à aprendizagem de **Programação Web**, cobrindo desde os fundamentos da Web (HTML, CSS, JavaScript) até arquitetura de aplicações, programação do lado servidor, APIs, persistência de dados, segurança, testes, containers, CI/CD e frameworks front-end modernos.

---

## Apresentação

Este material foi organizado para ser reutilizável por professores, estudantes e autodidatas em qualquer ambiente acadêmico ou de estudo independente. Os conteúdos combinam explicações conceituais, exemplos práticos de código, atividades aplicadas e uma proposta de projeto integrador.

Para mais detalhes sobre a organização pedagógica, consulte:

- [Apresentação e Orientações de Uso](docs/apresentacao.md)
- [Objetivos de Aprendizagem](docs/objetivos.md)
- [Planejamento Modular da Disciplina](docs/planejamento.md)
- [Referências Técnicas e Bibliográficas](docs/referencias.md)

---

## Objetivo Geral

Capacitar estudantes a projetar, desenvolver, validar, documentar e publicar aplicações web funcionais, aplicando padrões da Web, boas práticas de engenharia de software, arquitetura em camadas, segurança e fluxo colaborativo com versionamento.

---

## Conteúdos Abordados

- **Fundamentos da Web:** navegadores, padrões W3C, HTML5 semântico, SEO, CSS3 (Flexbox, Grid, responsividade) e JavaScript.
- **Arquitetura e Interatividade:** cliente-servidor, manipulação do DOM, páginas dinâmicas, consumo de APIs REST, AJAX, Fetch API e JSON.
- **Back-end e Persistência:** programação do lado servidor, arquitetura MVC, escalabilidade, protocolos HTTP/HTTPS, cookies, sessões, bancos de dados e ORM.
- **Interface e Experiência do Usuário:** GUI, IHC, UX, design responsivo, prototipação e website builders.
- **Engenharia, Qualidade e Deploy:** ambientes virtuais, gerenciadores de dependências, automação de build, CI/CD, Docker, hospedagem, Git/GitHub, segurança web e TDD.
- **Frameworks Front-end:** introdução prática a React, Angular e Vue.js.

---

## Tecnologias Utilizadas

- **Front-end:** HTML5, CSS3, JavaScript (ES6+), React, Angular, Vue.js, Vite.
- **Back-end e APIs:** Node.js, Python (Django), Java (Spring / Servlets), PHP, REST / JSON.
- **Qualidade e DevOps:** Git, GitHub, GitHub Actions, Docker, Jest, JUnit, Vercel.
- **Design e Prototipação:** Figma, Penpot, Framer.

---

## Estrutura do Repositório

```text
aula-programacao-web/
├── README.md                  # Visão geral e navegação principal
├── docs/                      # Documentação pedagógica e referências
│   ├── apresentacao.md
│   ├── objetivos.md
│   ├── planejamento.md
│   └── referencias.md
├── aulas/                     # Conteúdos teóricos e guias de aula (00 a 14)
├── atividades/                # Exercícios práticos e projeto integrador
│   ├── exercicios/
│   └── projetos/
├── complementar/              # Materiais de apoio (gestão ágil)
├── templates/                 # Modelos reutilizáveis para projetos dos estudantes
│   ├── projeto.md
│   ├── requisitos.md
│   ├── user-stories.md
│   └── readme-projeto.md
└── assets/                    # Diagramas visuais de apoio
```

---

## Navegação pelas Aulas

### Síntese e Fundamentos (Módulos 00 a 03)
- [00 — Resumo Estruturado de Programação Web](aulas/00-resumo-programacao-web.md)
- [01 — Conceitos e Padrões da Web](aulas/01-conceitos-da-web.md)
- [01.1 — HTML](aulas/01.1-html.md) | [01.1.1 — HTML e SEO](aulas/01.1.1-html-e-seo.md)
- [01.2 — CSS](aulas/01.2-css.md)
- [01.3 — JavaScript](aulas/01.3-javascript.md)
- [02 — Arquitetura de Aplicações Web](aulas/02-arquitetura-de-aplicacoes.md)
- [03 — Páginas Dinâmicas e Interatividade](aulas/03-paginas-dinamicas-e-interatividade.md)
- [03.1 — APIs e Consumo de Dados](aulas/03.1-apis-e-consumo-de-dados.md)

### Back-end, UI/UX e Arquitetura (Módulos 04 a 06)
- [04 — Programação do Lado Servidor](aulas/04-programacao-do-lado-servidor.md)
- [05 — Graphical User Interface (GUI)](aulas/05-graphical-user-interface.md)
- [05.1 — Interação Humano-Computador (IHC)](aulas/05.1-ihc.md)
- [05.2 — Experiência do Usuário (UX)](aulas/05.2-ux.md)
- [05.3 — Responsividade](aulas/05.3-responsividade.md)
- [05.4 — Prototipação](aulas/05.4-prototipacao.md)
- [05.5 — Website Builders](aulas/05.5-website-builders.md)
- [06 — Arquitetura de Software Web](aulas/06-arquitetura.md)
- [06.1 — Arquitetura MVC](aulas/06.1-arquitetura-mvc.md)
- [06.2 — Arquitetura de Sistemas Web Escaláveis](aulas/06.2-arquitetura-de-sistemas-web-escalaveis.md)

### Comunicação, Dados e APIs (Módulos 07 a 09)
- [07 — Comunicação Web](aulas/07-comunicacao-web.md)
- [07.1 — Cookies e Sessões](aulas/07.1-cookies-e-sessoes.md)
- [07.2 — Protocolos Web](aulas/07.2-protocolos-web.md)
- [08 — Banco de Dados na Web](aulas/08-banco-de-dados-na-web.md)
- [08.1 — Acesso a Banco de Dados](aulas/08.1-acesso-a-banco-de-dados.md)
- [08.2 — ORM e Frameworks de Persistência](aulas/08.2-orm-e-frameworks-de-persistencia.md)
- [08.3 — Sistemas Web com Chamadas Assíncronas](aulas/08.3-sistemas-web-com-chamadas-assincronas.md)
- [09 — Consumo de APIs](aulas/09-consumo-de-apis.md)

### Engenharia, Deploy, Segurança e Frameworks (Módulos 10 a 14)
- [10 — Ambientes Virtuais e Gerenciamento de Dependências](aulas/10-ambientes-virtuais-e-gerenciamento-de-dependencias.md)
- [10.1 — Automação e Build de Software](aulas/10.1-automacao-e-build-de-software.md)
- [11 — Hospedagem de Sistemas Web](aulas/11-hospedagem-de-sistemas-web.md)
- [12 — Versionamento e Deploy](aulas/12-versionamento-e-deploy.md)
- [13 — Segurança em Aplicações Web](aulas/13-seguranca-em-aplicacoes-web.md)
- [13.1 — Testes e TDD](aulas/13.1-testes-e-tdd.md)
- [14 — Frameworks Front-end](aulas/14-frameworks-front-end.md)

---

## Atividades, Projeto e Materiais Complementares

- **Projeto Prático:** [Projeto Integrador — Programação Web](atividades/projetos/projeto-integrador.md)
- **Atividade Prática de Frameworks:** [Atividade com Projetos Front-end (React, Angular e Vue)](atividades/exercicios/14.1-frameworks-front-end-atividade.md)
- **Material Complementar:** [Gestão de Backlog aplicada ao Quadro Scrum/Kanban](complementar/gestao-agil.md)
- **Templates para Estudantes:**
  - [Template de Proposta de Projeto](templates/projeto.md)
  - [Template de Especificação de Requisitos](templates/requisitos.md)
  - [Template de User Stories](templates/user-stories.md)
  - [Template de README para Projetos](templates/readme-projeto.md)

---

## Orientações de Utilização

- **Para professores:** os módulos são independentes e podem ser adaptados ao calendário acadêmico, à carga horária e à stack tecnológica escolhida pela instituição. Os critérios avaliativos do projeto integrador são sugestões configuráveis.
- **Para estudantes:** siga a sequência numérica das aulas, execute os exemplos localmente e utilize os arquivos em `templates/` como base para estruturar o repositório e a documentação do seu projeto.
