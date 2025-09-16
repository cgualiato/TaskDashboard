# Task Dashboard

## Descrição
Task Dashboard é uma aplicação web **React** que consome a API TaskManager, exibindo tarefas em um **dashboard interativo**. Este projeto demonstra:

- Desenvolvimento front-end moderno com React
- Integração com APIs REST
- Visualização de dados usando gráficos (Chart.js)
- Boas práticas de React e componentização

## Funcionalidades
- Exibe quantidade de tarefas concluídas e pendentes
- Gráfico de pizza interativo
- Estrutura pronta para adicionar mais dashboards e filtros

## Tecnologias
- React 18
- Chart.js
- React-Chartjs-2
- Axios
- JavaScript ES6+

## Estrutura do projeto
TaskDashboard/
├── src/
│   ├── App.js
│   └── index.js
├── package.json
└── README.md

## Como rodar
1. Instale dependências:
```bash
npm install
```
2. Inicie a aplicação:
```bash
npm start
```
3. Abra no navegador:
```
http://localhost:3000
```

## Observações
- Conecta com a API TaskManager em `http://localhost:8000/tasks/`
- Fácil de estender com novas funcionalidades, filtros ou gráficos adicionais