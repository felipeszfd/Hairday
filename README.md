
# Projeto Hairday

Projeto criado seguindo o guia da Rocketseat 🚀

## Descrição
O Hairday é uma aplicação web para agendamento de horários em um salão de beleza, desenvolvida com foco em JavaScript moderno (ES6+), manipulação de datas, organização de código e uso de ferramentas do ecossistema front-end.

> **Observação:** A pasta `dist/` é gerada automaticamente pelo Webpack durante o build e não deve ser versionada (adicione ao `.gitignore`).

## Estrutura do Projeto
```
index.html                # Página principal
package.json              # Gerenciamento de dependências
webpack.config.js         # Configuração do Webpack
server.json               # Base de dados fake para o JSON Server
src/
   main.js                 # Arquivo principal JS
   assets/                 # Imagens e outros assets
   styles/                 # CSS modularizado
      form.css
      global.css
      index.css
      schedule.css
dist/                     # (Gerada automaticamente pelo Webpack)
```

## Principais Tecnologias

- **JavaScript (ES6+)**: Toda a lógica da aplicação é feita em JS moderno, com módulos, funções e manipulação de DOM.
- **Day.js**: Biblioteca leve para manipulação e formatação de datas, utilizada para validar horários e datas dos agendamentos.
- **Webpack**: Utilizado para empacotar os arquivos JS, CSS e assets, facilitando o desenvolvimento e a produção.
- **Babel**: Transpila o código JS moderno para garantir compatibilidade com navegadores mais antigos.
- **JSON Server**: Simula uma API REST para persistência dos agendamentos, facilitando o desenvolvimento front-end sem necessidade de backend real.

## Como rodar o projeto

1. Instale as dependências:
   ```bash
   npm install
   ```
2. Inicie o JSON Server (API fake):
   ```bash
   npm run server
   ```
3. Inicie o servidor de desenvolvimento (Webpack Dev Server):
   ```bash
   npm run dev
   ```
4. Para gerar a versão de produção (build):
   ```bash
   npm run build
   ```
5. Acesse `http://localhost:3000` no navegador (ou a porta configurada no webpack.config.js).

## Funcionalidades
- Formulário para agendamento de horários
- Listagem de horários disponíveis
- Cancelamento de agendamentos
- Validação de datas e horários

## Observações
- O projeto segue a estrutura modular recomendada pela Rocketseat.
- O foco está em boas práticas de JavaScript, organização de código e uso de ferramentas modernas.
- O JSON Server é utilizado apenas para fins de desenvolvimento e testes.
