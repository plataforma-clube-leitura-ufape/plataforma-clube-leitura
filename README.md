# Plataforma Clube de Leitura

Projeto desenvolvido para a disciplina de **Engenharia de Software** do curso de **Bacharelado em Ciência da Computação** da **Universidade Federal do Agreste de Pernambuco (UFAPE)**, ministrada pela professora **Thaís Alves Burity Rocha**.

## Sobre o Projeto

Este sistema visa apoiar a criação e a organização de clubes de leitura presenciais ou virtuais, oferecendo recursos para gerenciar grupos, leituras, encontros e discussões entre participantes.

### Funcionalidades Esperadas

- Cadastro de clubes e participantes
- Definição de regras de participação
- Indicação e votação de livros
- Planejamento de leituras e metas
- Agendamento de encontros
- Registro de presença
- Fóruns de discussão por obra
- Acompanhamento das leituras realizadas pelo grupo

---

## Equipe

| Integrante | GitHub |
| :--- | :--- |
| Ana Clara Moura de Macedo | [@una-claire](https://github.com/una-claire) |
| Francisco Gomes da Silva Junior | [@SrTartaruga](https://github.com/SrTartaruga) |
| Gabryel Paes Ribeiro | [@Gabryel-Paes](https://github.com/Gabryel-Paes) |
| Ivieri Julião Ramos | [@Ivieri-Ramos](https://github.com/Ivieri-Ramos) |
| Victor Emanuel Couto Monteiro | [@victorcoutomonteiro-coder](https://github.com/victorcoutomonteiro-coder) |

---

## Tecnologias Utilizadas

### Backend (`/backend`)
- **Java 25** + **Spring Boot 4.2.0** (Maven Wrapper `3.9.11`)
- Spring Web, Spring Data JPA, Spring Validation e Spring Actuator
- **H2 Database** (banco em memória provisório até a definição do SGBD definitivo)
- Springdoc OpenAPI / Swagger UI
- Lombok e MapStruct
- **Qualidade:** Spotless (Palantir Java Format), Checkstyle e Maven Enforcer Plugin

### Frontend (`/frontend`)
- **Angular 22** + **TypeScript 6.0** + **SCSS** (SPA sem SSR)
- **Node.js 26** + **pnpm 10**
- Vitest (testes unitários)
- Orval
- **Qualidade:** ESLint (`angular-eslint`) e Prettier

### Ferramentas do Repositório
- **mise** (`mise.toml`) para padronização de versões da toolchain
- **Lefthook** (`lefthook.yaml`) para automação de hooks Git (`pre-commit`, `commit-msg` e `pre-push`)
- `.editorconfig` e `.gitattributes` para consistência de formatação e fins de linha

---

## Estrutura do Repositório

```text
plataforma-clube-leitura/
├── backend/         # API REST em Java + Spring Boot
├── frontend/        # Aplicação web em TypeScript + Angular
├── docs/            # Documentação do projeto
├── lefthook.yaml    # Hooks de qualidade e validação de commits
├── mise.toml        # Versões padronizadas das ferramentas e tarefa de setup
└── README.md
```

---

## Como Configurar e Executar

### Pré-requisitos

O projeto utiliza o [**mise**](https://mise.jdx.dev/) como pré-requisito obrigatório para instalar automaticamente as versões padronizadas das ferramentas definidas em `mise.toml` (`Java 25`, `Node 26`, `pnpm 10.34.10` e `Lefthook 2`) e para executar os hooks do Git.

Após clonar o repositório, execute na raiz:

```bash
mise install
mise run setup
```

> O comando `mise run setup` instala as dependências do frontend (`pnpm -C frontend install`) e ativa os hooks do Git (`lefthook install`).

---

### Executando o Backend (`/backend`)

A partir da raiz do repositório:

```bash
mise run dev:backend
```

Alternativamente, execute diretamente o método `main()` da classe `PlataformaClubeLeituraApplication` pela sua IDE (configurada com JDK 25).

Para rodar formatação, Checkstyle, testes e empacotamento:

```bash
mise run verify:backend
```

---

### Executando o Frontend (`/frontend`)

A partir da raiz do repositório:

```bash
mise run dev:frontend
```

> O comando `mise run dev:frontend` executa `pnpm start` (`ng serve`) e disponibiliza a aplicação em `http://localhost:4200`.

Para rodar checagem de formatação (Prettier), lint (ESLint), testes (Vitest) e build:

```bash
mise run verify:frontend
```

---

### Verificação Completa

Para executar todas as verificações de backend e frontend de uma só vez a partir da raiz:

```bash
mise run verify
```

---

## Fluxo de Contribuição e Padrões

1. **Conventional Commits:** todas as mensagens de commit são validadas pelo hook `commit-msg` no formato `<tipo>(<escopo-opcional>): <descrição>` (ex.: `feat(backend): criado entidade livro`).
   - Tipos aceitos: `feat`, `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `build`, `ci`, `chore`, `revert`.
2. **Verificações automáticas (Lefthook):**
   - `pre-commit`: formata e valida os arquivos modificados (`ESLint` + `Prettier` no frontend; `Spotless` + `Checkstyle` no backend).
   - `pre-push`: executa `./mvnw verify` e `pnpm run verify` conforme as pastas alteradas.
