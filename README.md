# Conversa com terminal 🚀🤖

<img width="836" height="417" alt="image" src="https://github.com/user-attachments/assets/43b22e91-b16f-4d29-990e-3bbbb7f18b94" />

![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express.js](https://img.shields.io/badge/Express.js-000000?style=for-the-badge&logo=express&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
[![Node.js CI](https://github.com/AliceSilva2012/teste_node-js/actions/workflows/node.js.yml/badge.svg)](https://github.com/AliceSilva2012/teste_node-js/actions/workflows/node.js.yml)
[![Live Demo](https://img.shields.io/badge/Live_Demo-Acessar_Site-000000?style=for-the-badge&logo=vercel&logoColor=white)](https://conversacomterminal.vercel.app)

> Uma aplicação interativa em Node.js com Orientação a Objetos que evoluiu de uma ferramenta de linha de comando (CLI) na **v1** para uma **interface visual de terminal no navegador (v2)** servida com Express.js.

---

## 💻 Sobre o Projeto

O projeto **Conversa com terminal** (`teste_node-js`) foi desenvolvido para praticar conceitos essenciais de back-end e integração full-stack com Node.js. Na **v2.0.0**, a lógica original de coleta e validação de dados (nome e idade) com a classe `Person` foi conectada a uma janela de terminal interativa no navegador construída com HTML, CSS e JavaScript.

Além disso, o repositório mantém a versão original via terminal (`index.js`) e conta com pipeline de integração contínua via **GitHub Actions** (`node.js.yml`), validando o código automaticamente nas versões 18.x, 20.x e 22.x do Node.js a cada `push` ou `pull request`.

---

## ⚙️ Funcionalidades

- **Interface Web Estilo Terminal:** Janela interativa no navegador para coletar o nome e a idade do usuário.
- **Reinicialização da conversa:** Permite iniciar novamente o fluxo de interação sem precisar atualizar a página.
- **Servidor Express.js:** Entrega os arquivos estáticos da pasta `public/` e expõe rotas (`POST /api/nome` e `POST /api/idade`) que processam as entradas no back-end.
- **Orientação a Objetos (POO):** Classe `Person` modularizada em `src/person.js`, responsável por instanciar o usuário e executar o método `sayName()`.
- **Validação e Sanitização de Inputs:** Remoção de espaços extras com `.trim()` e extração exclusiva de dígitos numéricos na idade com Regex (`replace(/\D/g, '')`).
- **Compatibilidade CLI (v1):** Mantém o modo clássico via linha de comando utilizando o módulo nativo `node:readline`.
- **Integração Contínua (CI):** Verificação automatizada de build e execução via GitHub Actions.

---

## 🧠 Fluxo da Arquitetura

```mermaid
flowchart LR
    A[👤 Usuário] -->|Nome / Idade| B[💻 Terminal Web]
    B -->|POST /api/nome| C[⚙️ Servidor Express]
    C -->|new Person| D[🧩 src/person.js]
    D -->|sayName| C
    B -->|POST /api/idade| C
    C -->|Regex dígitos| B
```

---

## 📸 Demonstração das Funcionalidades

### 1. Interface Visual de Terminal & Entrada de Nome (`POST /api/nome`)
A tela inicial carrega uma janela estilizada de console interativo (`public/index.html` e `style.css`) e aguarda o usuário digitar seu nome. Ao pressionar `Enter`, o `public/script.js` envia o valor via **Fetch API** para a rota `POST /api/nome`, onde o back-end instancia a classe `Person` (`src/person.js`) com `.trim()` e retorna a saudação executando o método `sayName()`.

<img width="838" height="183" alt="image" src="https://github.com/user-attachments/assets/f0c4b73f-51b3-4e30-b697-7930e87931d2" />

### 2. Validação Numérica de Idade (`POST /api/idade`) & Mensagem Final
Na segunda etapa do fluxo, o terminal solicita a idade e dispara os dados para a rota `POST /api/idade`. No servidor (`src/server.js`), uma Expressão Regular (`replace(/\D/g, '')`) sanitiza a entrada extraindo apenas os dígitos numéricos antes de exibir a mensagem personalizada de boas-vindas na tela.

<img width="830" height="265" alt="image" src="https://github.com/user-attachments/assets/7e7f9fd5-8f9e-4ec2-a7b3-616686f9d99d" />

### 3. Reinicialização da Conversa sem Reload
Ao concluir o atendimento, o usuário pode reiniciar o fluxo interativo diretamente pela interface, limpando o estado atual do terminal e iniciando uma nova sessão com a classe `Person` sem precisar recarregar a página no navegador.

<img width="827" height="368" alt="image" src="https://github.com/user-attachments/assets/e2572a83-cf16-473e-ba21-8fc94afea19c" />

---

## 🏗️ Arquitetura

O projeto utiliza uma arquitetura dividida em duas camadas principais:

- **Front-end (`public/`):** responsável pela interface visual, interação com o usuário e comunicação com a API utilizando Fetch API.
- **Back-end (`src/`):** responsável pelo processamento das requisições HTTP, validação dos dados e gerenciamento da lógica de negócio por meio da classe `Person`.

---

## 📊 Estrutura de Fluxo do Sistema

Abaixo está o caminho dos dados entre o navegador (`public/`) e o servidor Node.js (`src/`) durante a execução:

| Etapa | Origem / Arquivo | Ação / Exemplo de Retorno |
| :--- | :--- | :--- |
| **1. Entrada do Nome** | `public/index.html` + `script.js` | Envia o nome digitado via `POST /api/nome` |
| **2. Instanciação** | `src/server.js` + `src/person.js` | `const pessoa = new Person(respostaNome.trim());` |
| **3. Saudação** | `Person.sayName()` | `"Olá, Alice!"` e pergunta `"Qual é a sua idade?"` |
| **4. Entrada da Idade** | `public/script.js` | Envia a idade digitada via `POST /api/idade` |
| **5. Validação Numérica** | `src/server.js` | Extrai os números com `replace(/\D/g, '')` |
| **6. Mensagem Final** | Tela do Terminal | `"Bem-vindo(a) ao nosso sistema operacional, Alice!"` |

---

## 🛠️ Tecnologias Utilizadas

- **Node.js & Express.js:** Servidor HTTP, gerenciamento de rotas (`POST`), middlewares (`express.json` e `express.static`) e módulos CommonJS.
- **JavaScript (ES6+):**
  - Programação Orientada a Objetos (`class Person`).
  - Requisições assíncronas no front-end (`fetch` com `async/await`).
  - Manipulação do DOM (`createElement`, `appendChild`, eventos `keydown`).
  - Expressões Regulares (Regex) e manipulação de strings.
- **HTML5 & CSS3:** Estruturação semântica e layout de terminal estilizado com Flexbox.
- **GitHub Actions:** Pipeline de CI para validação automatizada do projeto.
- **Git & GitHub:** Controle de versão com branches (`main`, `v1` e `v2`) e releases semânticas (`v1.0.0`, `v2.0.0`).

---

## 🌎 Teste meu projeto no seu navegador!

- **🔗 Conversa com Terminal:** [VEJA ESTE PROJETO NO SEU NAVEGADOR!](https://conversacomterminal.vercel.app)

---

## 🚀 Como Executar o Projeto Localmente

Caso queira clonar o projeto e rodar o código diretamente na sua máquina, siga os passos abaixo:

### Pré-requisitos
- [Node.js](https://nodejs.org/) instalado (versão 18.x ou superior recomendada).
- [Git](https://git-scm.com) instalado na máquina.
- Um editor de código como o [VS Code](https://code.visualstudio.com/).

### ☕ Passo a Passo

1. **Clone este repositório:**
   ```bash
   git clone https://github.com/AliceSilva2012/teste_node-js.git
   ```

2. **Acesse a pasta do projeto:**
   ```bash
   cd teste_node-js
   ```

3. **Instale as dependências (Express):**
   ```bash
   npm install
   ```

4. **Execute a versão Web (v2):**
   ```bash
   node src/server.js

   # Ou, para testar a versão clássica via terminal (v1): 
   node index.js
   ```

5. **Acesse no navegador:**
   O link HTTP abaixo serve apenas de exemplo, o link real será dado no terminal do seu editor de código:
   ```bash
   http://localhost:3000 
   ```

---

## 🤖 Desenvolvimento & Suporte com IA

Este projeto foi desenvolvido com o auxílio de Inteligência Artificial (**Google Gemini Pro**) como ferramenta de apoio técnico durante a evolução da **v1 (CLI)** para a **v2 (Full-Stack)**, auxiliando na arquitetura cliente-servidor com Express.js, configuração de deploy serverless na Vercel e estruturação da documentação.

---

## 📁 Estrutura de Arquivos

```text
teste_node-js/
├── .github/
│   └── workflows/
│       └── node.js.yml      # Pipeline de CI/CD no GitHub Actions (testa nas versões 18, 20 e 22 do Node)
├── public/                  # Camada Front-end (arquivos estáticos servidos pelo Express)
│   ├── index.html           # Estrutura HTML da janela de terminal interativo
│   ├── style.css            # Estilização visual do console e layout Flexbox
│   └── script.js            # Captura de eventos, manipulação do DOM e requisições Fetch API
├── src/                     # Camada Back-end (servidor e regras de negócio)
│   ├── server.js            # Servidor Express com rotas POST (/api/nome e /api/idade)
│   └── person.js            # Classe Person (POO) com construtor e método sayName()
├── index.js                 # Versão original CLI via terminal usando o módulo nativo node:readline
├── package.json             # Dependências (Express), scripts e metadados do projeto
└── .gitignore               # Arquivos e pastas ignorados pelo Git (ex: node_modules)
```

---

<div align="center">
  <p>Gostou? Deixa uma estrela no repositório! ⭐️</p>
</div>
