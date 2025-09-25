### 🎯 Objetivos do Projeto

- Demonstrar boas práticas de automação de testes E2E
- Fornecer uma estrutura organizada e escalável para testes
- Simular cenários reais de teste em aplicações web
- Servir como base para projetos de automação de testes

## 🏗️ Estrutura do Projeto

```
cypress-lab/
├── 📁 cypress/                    # Diretório principal dos testes
│   ├── 📁 e2e/                   # Testes end-to-end
│   │   ├── login.cy.js           # Testes de login
│   │   ├── signup.cy.js          # Testes de cadastro
│   │   ├── product.cy.js         # Testes de produtos
│   │   └── user.cy.js            # Testes de usuário
│   ├── 📁 fixtures/              # Dados de teste
│   │   ├── loginData.json        # Dados para login
│   │   ├── userData.json         # Dados de usuário
│   │   └── example.json          # Dados de exemplo
│   ├── 📁 page/                  # Page Object Pattern
│   │   ├── 📁 actions/           # Ações das páginas
│   │   │   ├── global.js         # Ações globais
│   │   │   ├── login.js          # Ações de login
│   │   │   ├── signup.js         # Ações de cadastro
│   │   │   └── product.js        # Ações de produtos
│   │   └── 📁 elements/           # Elementos das páginas
│   │       ├── global.js         # Elementos globais
│   │       ├── home.js           # Elementos da home
│   │       ├── login.js          # Elementos de login
│   │       ├── signup.js         # Elementos de cadastro
│   │       └── product.js        # Elementos de produtos
│   ├── 📁 support/               # Configurações de suporte
│   │   ├── commands.js           # Comandos customizados
│   │   ├── e2e.js               # Configurações E2E
│   │   └── index.js             # Configurações gerais
│   └── 📁 utils/                 # Utilitários
│       └── index.js             # Funções utilitárias
├── 📁 config/                    # Configurações de ambiente
│   ├── dev.json                 # Configuração de desenvolvimento
│   └── qa.json                  # Configuração de QA
├── 📁 img/                       # Imagens do projeto
├── cypress.config.js            # Configuração principal do Cypress
├── package.json                 # Dependências e scripts
└── README.md                    # Este arquivo
```

## 🚀 Funcionalidades

### 🧪 Suite de Testes

- ✅ **[ServeRest](https://serverest.dev/)** - API que simula um e-commerce para testes
- ✅ **[Cypress](https://www.cypress.io/)** - Framework de automação de testes
- ✅ **[Faker](https://www.npmjs.com/package/faker)** - Geração de dados aleatórios para testes
- ✅ **Page Object Pattern** - Padrão para organização da estrutura de testes
- ✅ **Configuração de Ambientes** - Execução em múltiplos ambientes
- ✅ **Retry de Testes** - Repetição de testes falhos para evitar flakiness

## 🛠️ Configuração e Instalação

### Pré-requisitos

- Node.js (versão 14 ou superior)
- npm ou yarn

### Instalação

1. **Instale as dependências**

   ```bash
   npm install
   ```
2. **Execute os testes**

   ```bash
   # Abrir o Cypress Test Runner
   npx cypress open

   # Executar testes em modo headless
   npm test
   ```

## 📝 Scripts Disponíveis

### Execução de Testes

```bash
# Executar todos os testes
npm test

# Executar no Chrome
npm run test:chrome

# Executar com configuração específica
npx cypress run --env configFile=dev
```

### Qualidade de Código

```bash
# Formatar código
npm run prettier

# Verificar linting
npm run eslint
```

### Relatórios

```bash
# Gerar relatório consolidado
npm run report:merge

# Gerar relatório HTML
npm run report:generate
```

## 🌍 Ambientes de Teste

O projeto suporta múltiplos ambientes através de arquivos de configuração:

### Ambiente QA (Padrão)

- **URL**: https://front.serverest.dev
- **API**: https://serverest.dev
- **Configuração**: `config/qa.json`

### Ambiente de Desenvolvimento

- **URL**: http://dev.realworld.io.fakeurl/#
- **API**: https://serverest.fakeurl
- **Configuração**: `config/dev.json`

### Como usar diferentes ambientes

```bash
# Usar ambiente de desenvolvimento
npx cypress run --env configFile=dev

# Usar ambiente QA (padrão)
npx cypress run --env configFile=qa
```

## 🎯 Padrões e Boas Práticas

### Page Object Pattern

O projeto utiliza o padrão Page Object para organizar os testes:

- **Elements**: Definem os seletores dos elementos da página
- **Actions**: Contêm as ações que podem ser realizadas na página
- **Tests**: Contêm os cenários de teste propriamente ditos

### Estrutura de um Teste

```javascript
describe('Nome do Teste', () => {
  beforeEach(() => {
    // Configuração inicial
  });

  it('Deve realizar uma ação específica', () => {
    // Arrange - Preparação
    // Act - Ação
    // Assert - Verificação
  });
});
```

### Comandos Customizados

O projeto inclui comandos customizados para facilitar a manutenção:

```javascript
// Login via API
cy.loginAPI(email, password);

// Login via interface
cy.login(email, password);
```

## 📊 Relatórios e Métricas

### Relatórios de Execução

- **Mochawesome**: Relatórios HTML detalhados
- **Vídeos**: Gravação automática das execuções
- **Screenshots**: Capturas em caso de falhas

### Configuração de Retry

- **Modo aberto**: 0 tentativas
- **Modo headless**: 2 tentativas

## 🔧 Configurações Avançadas

### Parâmetros do Cypress

```bash
# Especificar navegador
--browser chrome

# Modo headless
--headless

# Modo com interface
--headed

# Arquivo específico
--spec 'cypress/e2e/login.cy.js'

# Configuração de viewport
--config viewportWidth=1920,viewportHeight=1080
```

### Variáveis de Ambiente

```bash
# Definir variáveis customizadas
--env baseUrl=https://meu-site.com,apiUrl=https://api.meu-site.com
```

### Padrão de Commits

Este projeto segue o padrão [Conventional Commits](https://www.conventionalcommits.org/):

- `feat:` nova funcionalidade
- `fix:` correção de bug
- `docs:` documentação
- `style:` formatação
- `refactor:` refatoração
- `test:` testes
- `chore:` tarefas de manutenção

## 📚 Referências e Links Úteis

- [Documentação do Cypress](https://docs.cypress.io/)
- [ServeRest API](https://serverest.dev/)
- [Conventional Commits](https://www.conventionalcommits.org/)
- [Page Object Pattern](https://martinfowler.com/bliki/PageObject.html)
- [Faker.js](https://fakerjs.dev/)
