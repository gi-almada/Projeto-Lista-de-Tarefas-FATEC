# 📝 Lista de Tarefas — API REST com Spring Boot e Interface Thymeleaf

Projeto acadêmico (FATEC) que implementa uma **Lista de Tarefas** com:

- uma **API REST** em JSON (`/api/tarefas`) com as operações de CRUD (criar, listar, buscar, atualizar e excluir);
- uma **interface web** renderizada no servidor com **Thymeleaf** (`/tarefas`);
- um banco de dados **H2 em memória**, com console web para consulta (`/h2-console`).

A API e a interface web usam a mesma camada de serviço e o mesmo banco.

Tutorial seguido: [Lista de Tarefas 01 — API REST com Spring Boot & Interface Thymeleaf](https://ricardotecpro.github.io/portal_jekyll/catalogo_projetos/fullstack_tarefas_01_spring_api/index.html)

## 🛠️ Tecnologias

- Java 21
- Spring Boot 4.1.2
- Spring Web MVC
- Spring Data JPA (Hibernate)
- Thymeleaf + Bootstrap 5 (via CDN)
- H2 Database (em memória) + H2 Console
- Lombok
- Maven (com Maven Wrapper — não é preciso instalar o Maven)

## ▶️ Como executar

Pré-requisito: **JDK 21** instalado (confira com `java --version`).

Abra o terminal na pasta do projeto (onde está o `pom.xml`).

**Windows (PowerShell ou Prompt de Comando):**

```powershell
.\mvnw.cmd spring-boot:run
```

**Linux ou macOS:**

```bash
./mvnw spring-boot:run
```

Quando aparecer `Started ListadetarefasApiApplication`, a aplicação está pronta em http://localhost:8080.

Para rodar os testes automatizados:

```bash
./mvnw test        # Linux/macOS
.\mvnw.cmd test    # Windows
```

> ⚠️ A configuração `server.address=0.0.0.0` faz a aplicação aceitar conexões de outros computadores da mesma rede, não só do seu. Em rede pública ou compartilhada, use `server.address=127.0.0.1` para restringir ao seu computador.

## 🔌 Endpoints da API REST

| Método | Rota | Corpo (JSON) | Sucesso | Erro |
|---|---|---|---|---|
| GET | `/api/tarefas` | — | 200 OK (lista; `[]` se vazia) | — |
| GET | `/api/tarefas/{id}` | — | 200 OK | 404 Not Found |
| POST | `/api/tarefas` | `{"descricao": "...", "concluida": false}` | 201 Created | — |
| PUT | `/api/tarefas/{id}` | `{"descricao": "...", "concluida": true}` | 200 OK | 404 Not Found |
| DELETE | `/api/tarefas/{id}` | — | 204 No Content | 404 Not Found |

Nas requisições com corpo, envie o cabeçalho `Content-Type: application/json`.

Exemplo com curl:

```bash
curl -X POST http://localhost:8080/api/tarefas \
  -H "Content-Type: application/json" \
  -d '{"descricao":"Estudar fundamentos de Spring Boot","concluida":false}'
```

## 🖥️ Interface web — `/tarefas`

Acesse http://localhost:8080/tarefas para adicionar, concluir/reabrir e excluir tarefas pelo navegador.

## 🗄️ Console do H2 — `/h2-console`

Acesse http://localhost:8080/h2-console e preencha:

| Campo | Valor |
|---|---|
| JDBC URL | `jdbc:h2:mem:testdb` |
| User Name | `sa` |
| Password | *(deixe em branco)* |

Depois de conectar, rode `SELECT * FROM TB_TAREFAS;`.

O banco fica na memória: os dados são apagados sempre que a aplicação é reiniciada.

## 🌳 Estrutura de pastas

```
.
├── pom.xml                                        ← Dependências e configuração do Maven
├── mvnw / mvnw.cmd                                ← Maven Wrapper (Linux/macOS e Windows)
├── .mvn/wrapper/maven-wrapper.properties
└── src/
    ├── main/
    │   ├── java/br/com/curso/listadetarefas/api/
    │   │   ├── ListadetarefasApiApplication.java  ← Classe principal (método main)
    │   │   └── tarefa/
    │   │       ├── Tarefa.java                    ← Entidade JPA (tabela tb_tarefas)
    │   │       ├── TarefaRepository.java          ← Acesso ao banco (Spring Data JPA)
    │   │       ├── TarefaService.java             ← Regras de negócio
    │   │       ├── TarefaRestController.java      ← API REST (/api/tarefas)
    │   │       └── TarefaWebController.java       ← Interface web (/tarefas)
    │   └── resources/
    │       ├── application.properties             ← Porta, banco H2 e Thymeleaf
    │       └── templates/tarefas.html             ← Página web (Thymeleaf + Bootstrap)
    └── test/java/br/com/curso/listadetarefas/api/
        └── ListadetarefasApiApplicationTests.java ← Teste de inicialização do contexto
```

## 📌 Diferenças em relação ao tutorial

- **Console do H2 no Spring Boot 4:** o console virou um módulo separado. Foi adicionada a dependência `org.springframework.boot:spring-boot-h2console` no `pom.xml`. Sem ela, `/h2-console` retorna 404.
- **Comentário de `server.address`:** o tutorial diz "conexões locais", mas `0.0.0.0` libera o acesso pela rede. O valor foi mantido e o comentário foi corrigido.
- **Nomes dos starters:** no Spring Boot 4, `spring-boot-starter-web` passou a se chamar `spring-boot-starter-webmvc`, e os testes usam starters específicos (`*-test`).
