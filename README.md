# Sistema-de-Biblioteca-BookTrack---PROT-TIPO-01
O trabalho publicado é referente a uma atividade avaliativa do curso de Análise e Desenvolvimento de Sistemas da Universidade Potiguar (UNP).

# BookTrack — Sistema de Gerenciamento de Biblioteca

# Equipe/Grupo:

**1. Luan Calixto Barbosa | 12826124000@ulife.com.br (E-mail institucional)**

**2. Felipe Gabriel Costa de Lima | 12826120702@ulife.com.br (E-mail institucional)**

**3. Gabriel Felinto Rodrigues | 12826127117@ulife.com.br (E-mail institucional)**

**4. Mateus Batista de Siqueira Souza Dantas | 12826116593@ulife.com.br (E-mail institucional)**

**5. João Vitor Pegado Autonamo | 12826133893@ulife.com.br (E-mail institucional)**


**Sumário**

- [O que é o projeto](#o-que-é-o-projeto)
- [Problema que o projeto resolve](#problema-que-o-projeto-resolve)
- [Principais funcionalidades](#principais-funcionalidades)
- [Tecnologias utilizadas](#tecnologias-utilizadas)
- [Requisitos necessários para execução](#requisitos-necessários-para-execução)
- [Como baixar ou clonar o projeto](#como-baixar-ou-clonar-o-projeto)
- [Como instalar as dependências](#como-instalar-as-dependências)
- [Como configurar o banco de dados](#como-configurar-o-banco-de-dados)
- [Como criar ou importar a estrutura do banco](#como-criar-ou-importar-a-estrutura-do-banco)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Como compilar e executar a aplicação](#como-compilar-e-executar-a-aplicação)
- [Credenciais de teste](#credenciais-de-teste)
- [Como testar as principais funcionalidades](#como-testar-as-principais-funcionalidades)
- [Configurações adicionais necessárias](#configurações-adicionais-necessárias)
- [Estrutura geral do projeto](#estrutura-geral-do-projeto)
- [Solução de problemas](#solução-de-problemas)
- [Limitações conhecidas](#limitações-conhecidas)

---

## O que é o projeto

O **BookTrack** é um sistema de gerenciamento de biblioteca feito em **Java**, executado no terminal (aplicação de console). Ele registra livros, clientes, empréstimos e devoluções. Cada pessoa acessa apenas o que o seu perfil permite (bibliotecário, cliente ou gerente), e **os dados ficam gravados em um banco SQLite**, então continuam lá quando o programa é fechado e aberto de novo.

Foi desenvolvido por uma equipe do curso de Análise e Desenvolvimento de Sistemas, na UC Projeto e Engenharia de Software (Projeto A3), aplicando Programação Orientada a Objetos, padrões de projeto e integração com banco de dados via JDBC.

---

## Problema que o projeto resolve

Controlar empréstimos de livros em papel ou em planilhas costuma dar errado: o exemplar sai e o estoque não muda, ninguém sabe quantos livros uma pessoa já pegou, o prazo de devolução é calculado de cabeça e não sobra um histórico confiável.

O BookTrack resolve isso ao calcular o prazo automaticamente, limitar quantos livros cada cliente pode ter, atualizar o estoque a cada empréstimo e devolução, identificar devoluções com atraso e guardar o histórico de tudo no banco de dados.

---

## Principais funcionalidades

O BookTrack tem **três perfis de acesso**, cada um com o seu próprio menu:

| Perfil | O que pode fazer |
|---|---|
| **Bibliotecário** | Cadastrar livros e clientes, consultar catálogo e disponibilidade, registrar empréstimos e devoluções, consultar empréstimos |
| **Cliente** | Consultar catálogo e disponibilidade, ver seus empréstimos em andamento e seu histórico |
| **Gerente** | Apenas consulta: catálogo, empréstimos, devoluções e usuários cadastrados (não altera nada) |

### Regras de negócio

- Cada cliente pode ter **até 2 livros emprestados** ao mesmo tempo.
- O prazo de empréstimo é de **7 dias**, e as datas são calculadas automaticamente.
- Livro sem exemplares disponíveis **não pode ser emprestado**.
- Na devolução, o sistema registra a data, repõe o exemplar no estoque e informa se a devolução foi **no prazo** ou **com atraso**.
- Não há multas nem renovação de empréstimos.
- Capacidade: até 100 livros, 100 clientes e 100 empréstimos.

Um empréstimo pode estar em uma destas situações: `EM ANDAMENTO`, `DEVOLVIDO NO PRAZO` ou `DEVOLVIDO COM ATRASO`.

Na primeira execução, o sistema já cadastra **6 livros** de exemplo para facilitar o uso.

---

## Tecnologias utilizadas

| Tecnologia | Uso |
|---|---|
| **Java 11+** | Linguagem de programação |
| **SQLite** | Banco de dados local, em um único arquivo (`booktrack.db`) |
| **JDBC** (driver `xerial/sqlite-jdbc`) | Integração entre a aplicação e o banco |
| **`java.time.LocalDate`** | Datas de empréstimo, prazo e devolução |
| **`java.util.Scanner`** | Interação com o usuário no terminal |
| **Padrões de projeto** | Singleton, Facade e Factory |
| **Git e GitHub** | Controle de versões e hospedagem do código |

O projeto **não usa Maven nem Gradle** e não tem framework de interface. A única dependência externa é o driver SQLite JDBC.

---

## Requisitos necessários para execução

| Item | Versão | Como conferir |
|---|---|---|
| **JDK** (Java Development Kit) | 11 ou superior | `java -version` e `javac -version` |
| **Driver SQLite JDBC** | `sqlite-jdbc-3.54.1.0.jar` (ou versão compatível) | Deve estar na pasta `lib/` |
| **Git** (para clonar) | Qualquer versão recente | `git --version` |

Os dois comandos de versão do Java precisam responder. Se o `javac` não for encontrado, é provável que apenas o JRE esteja instalado, e será necessário instalar o JDK.

Não é preciso instalar o SQLite separadamente: o driver já traz o SQLite embutido. Também **não há chaves de API, contas ou servidores** envolvidos.

*(Opcional)* **VS Code** com a extensão **Extension Pack for Java**, caso prefira executar pelo editor.

---

## Como baixar ou clonar o projeto

**Opção 1: clonar com Git** (substitua pelo endereço do repositório):

```bash
git clone https://github.com/<usuario>/<repositorio>.git
cd <repositorio>
```

**Opção 2: baixar o ZIP.** No GitHub, clique em **Code → Download ZIP**, extraia o arquivo e abra um terminal dentro da pasta extraída.

Daqui em diante, **todos os comandos devem ser executados na raiz do projeto**, a pasta que contém o `Main.java`.

---

## Como instalar as dependências

A única dependência do projeto é o driver SQLite JDBC. Não há `npm`, `pip`, Maven ou Gradle.

### 1. Confira a estrutura de pastas

Depois de baixar, você deve ver algo assim:

```text
Biblioteca/
├── lib/
│   └── sqlite-jdbc-3.54.1.0.jar
└── Main.java
```

### 2. Instale a dependência: o driver SQLite JDBC

O repositório já deve trazer o `.jar` dentro de `lib/`, e nesse caso **não é preciso instalar mais nada**. Se a pasta `lib/` não existir ou estiver sem o arquivo, faça assim:

1. Crie a pasta `lib` na raiz do projeto, ao lado do `Main.java`.
2. Baixe o arquivo **`sqlite-jdbc-3.54.1.0.jar`** (ou outra versão compatível do `xerial/sqlite-jdbc`) na página de releases do [xerial/sqlite-jdbc](https://github.com/xerial/sqlite-jdbc/releases) ou no [Maven Central](https://central.sonatype.com/artifact/org.xerial/sqlite-jdbc).
3. Salve o arquivo dentro de `lib/`.

Pontos de atenção:

- Baixe o `.jar` **completo**, com cerca de 13 a 14 MB.
- **Não** use as versões `-sources.jar`, `-javadoc.jar` ou `-without-natives.jar` isoladamente.
- **Não extraia** o conteúdo do `.jar`. Ele deve permanecer como um arquivo único.

### 3. Compile o projeto

```bash
javac -encoding UTF-8 -d out -cp "lib/*" Main.java
```

Isso gera os arquivos compilados na pasta `out/`. Se o comando terminar sem mensagens, deu certo.

---

## Como configurar o banco de dados

O BookTrack usa **SQLite**, um banco que vive em um único arquivo e não precisa de servidor, usuário ou senha de banco.

**Não é preciso fazer nenhuma configuração.** Na primeira execução, a própria aplicação:

1. cria o arquivo `booktrack.db` na pasta atual;
2. cria as tabelas `livros`, `clientes` e `emprestimos`, caso não existam;
3. cadastra os 6 livros iniciais (somente quando o banco ainda não tem nenhum livro).

---

## Como criar ou importar a estrutura do banco

**Criar:** a aplicação cria a estrutura sozinha na primeira execução (veja acima). Não é necessário rodar nenhum script.

**Criar manualmente (opcional):** este é o script equivalente ao que a aplicação executa. Salve-o como `schema.sql` e rode com o programa `sqlite3`:

```sql
PRAGMA foreign_keys = ON;

CREATE TABLE IF NOT EXISTS livros (
    codigo     INTEGER PRIMARY KEY,
    titulo     TEXT    NOT NULL,
    autor      TEXT    NOT NULL,
    quantidade INTEGER NOT NULL
);

CREATE TABLE IF NOT EXISTS clientes (
    id            INTEGER PRIMARY KEY,
    nome_completo TEXT NOT NULL,
    usuario       TEXT NOT NULL UNIQUE,
    senha         TEXT NOT NULL
);

CREATE TABLE IF NOT EXISTS emprestimos (
    id              INTEGER PRIMARY KEY,
    id_cliente      INTEGER NOT NULL,
    codigo_livro    INTEGER NOT NULL,
    data_emprestimo TEXT    NOT NULL,
    data_prevista   TEXT    NOT NULL,
    data_devolucao  TEXT,
    situacao        TEXT    NOT NULL,
    FOREIGN KEY (id_cliente)   REFERENCES clientes(id),
    FOREIGN KEY (codigo_livro) REFERENCES livros(codigo)
);
```

```bash
sqlite3 booktrack.db < schema.sql
```

As datas são gravadas como texto no formato `AAAA-MM-DD`, e a situação do empréstimo assume `EM ANDAMENTO`, `DEVOLVIDO NO PRAZO` ou `DEVOLVIDO COM ATRASO`.

**Importar um banco existente:** com o programa fechado, copie o arquivo `.db` para a raiz do projeto (a pasta do `Main.java`) com o nome `booktrack.db`. Na próxima execução, o sistema usa os dados desse arquivo.

**Recomeçar do zero:** feche o programa e apague o arquivo `booktrack.db`. Na próxima execução ele será recriado com os 6 livros iniciais. Para fazer backup, basta copiar o arquivo.

---

## Variáveis de ambiente

**Não há nenhuma.** O projeto não usa `.env`, chaves de API nem arquivos de configuração. O único recurso externo é o arquivo `booktrack.db`, criado na pasta de onde o programa é executado.

---

## Como compilar e executar a aplicação

Com o projeto compilado (passo 3 da instalação), execute:

```bash
# Linux / macOS (o separador do classpath é ":")
java -cp "out:lib/*" Main

# Windows (o separador do classpath é ";")
java -cp "out;lib/*" Main
```

O menu inicial aparece no terminal. Para encerrar, escolha **2. Encerrar sistema**.

> **Importante:** execute sempre a partir da raiz do projeto. O `booktrack.db` é criado e lido na pasta em que o comando é executado. Se o programa for iniciado de outro local, um banco novo e vazio será criado ali, e os dados anteriores parecerão ter desaparecido.

### Executar pelo VS Code

1. Instale o **JDK 11+** e a extensão **Extension Pack for Java**.
2. Abra a pasta do projeto no VS Code (**File → Open Folder**).
3. Confirme que o `.jar` está em `lib/`. A extensão normalmente o reconhece sozinha. Caso contrário, abra o painel **Java Projects**, localize **Referenced Libraries** e clique em `+` para adicioná-lo.
4. Abra o `Main.java` e clique em **Run** acima do método `main`.

### Modo de desenvolvimento, produção e testes

O BookTrack é uma aplicação de console simples, por isso **não há distinção entre modo de desenvolvimento e produção**: existe um único modo de execução, o descrito acima. O projeto **não possui testes automatizados**. A verificação é manual, pelo roteiro da seção "Como testar as principais funcionalidades".

---

## Credenciais de teste

### Funcionários

As contas dos funcionários já existem no sistema:

| Perfil | Usuário | Senha |
|---|---|---|
| Gerente | `gerente01` | `gerente123` |
| Bibliotecário 1 | `bibliotecario01` | `biblio123` |
| Bibliotecário 2 | `bibliotecario02` | `biblio456` |

### Clientes

Os clientes **não existem no início**. Entre como bibliotecário, escolha **2. Cadastrar cliente** e informe nome, usuário e senha (por exemplo, `maria` / `123`). O sistema mostra as credenciais para entregar à pessoa, e a partir daí ela entra com o perfil de cliente.

---

## Como testar as principais funcionalidades

Um roteiro manual de cerca de cinco minutos, que passa pelos três perfis:

1. **Entrar como bibliotecário.** Escolha **1. Entrar** e use `bibliotecario01` / `biblio123`.
2. **Cadastrar um cliente.** Opção **2. Cadastrar cliente**. Anote o usuário e a senha.
3. **Registrar um empréstimo.** Opção **5. Registrar empréstimo**: informe o ID do cliente (o primeiro cliente tem ID `1`) e o código do livro (por exemplo, `1`). O sistema mostra o número do empréstimo e a data limite de devolução (7 dias).
4. **Conferir o estoque.** Opção **4. Consultar disponibilidade de livros**: a quantidade do livro diminuiu em uma unidade.
5. **Testar o limite de 2 livros.** Registre um segundo empréstimo para o mesmo cliente e tente um terceiro. O sistema deve recusar com a mensagem de limite máximo.
6. **Testar livro indisponível.** O livro de código `3` tem apenas 1 exemplar. Empreste-o e tente emprestar de novo: o sistema deve informar que não há exemplares.
7. **Registrar uma devolução.** Opção **6. Registrar devolução**: informe o número do empréstimo. O sistema mostra a data e a situação (`DEVOLVIDO NO PRAZO`). Consulte a disponibilidade de novo e veja o estoque restaurado.
8. **Conferir a persistência.** Saia (opção **8. Sair** e depois **2. Encerrar sistema**), execute o programa de novo e consulte os empréstimos: os dados continuam lá.
9. **Entrar como cliente.** Use o usuário e a senha do cliente. Confira **3. Consultar meus empréstimos** e **4. Consultar meu histórico**.
10. **Entrar como gerente.** Use `gerente01` / `gerente123`. Confira empréstimos, devoluções e usuários cadastrados. O menu do gerente não tem nenhuma opção que altere dados.

### Testando uma devolução com atraso (opcional)

A situação `DEVOLVIDO COM ATRASO` só ocorre depois de 7 dias. Para vê-la sem esperar, com o programa **fechado** e o `sqlite3` instalado, antecipe a data prevista de um empréstimo em andamento (troque o `1` pelo número do empréstimo) e abra o sistema de novo:

```bash
sqlite3 booktrack.db "UPDATE emprestimos SET data_prevista = '2020-01-01' WHERE id = 1;"
```

Ao registrar a devolução desse empréstimo, a situação será `DEVOLVIDO COM ATRASO`.

---

## Configurações adicionais necessárias

Nenhuma é obrigatória para rodar o sistema. Estas informações podem ser úteis:

- **Local do banco de dados.** Fixo em `booktrack.db`, na pasta de execução.
- **Codificação dos caracteres.** O código-fonte está em UTF-8, e por isso o comando de compilação usa `-encoding UTF-8`.
- **Regras de empréstimo.** O limite de 2 livros e o prazo de 7 dias ficam nos atributos `limiteLivrosPorCliente` e `prazoDias` da classe `SistemaBiblioteca`, no `Main.java`. Depois de alterar, compile de novo.

---

## Estrutura geral do projeto

```text
Biblioteca/
├── Main.java                       Código-fonte (todas as classes)
├── lib/
│   └── sqlite-jdbc-3.54.1.0.jar    Driver do banco (única dependência)
├── out/                            Arquivos compilados (gerada na compilação)
└── booktrack.db                    Banco de dados (gerado na primeira execução)
```

### Classes do `Main.java`

| Classe | Responsabilidade |
|---|---|
| `Livro`, `Cliente`, `Emprestimo` | Representam os dados do domínio |
| `EmprestimoFactory` | Cria os empréstimos e calcula as datas (padrão **Factory**) |
| `CatalogoLivros`, `CadastroClientes`, `RegistroEmprestimos` | Guardam e buscam os dados em memória |
| `BancoDados` | Persistência no SQLite via JDBC, com transações |
| `SistemaBiblioteca` | Coordena os subsistemas e concentra as regras de negócio (padrões **Singleton** e **Facade**) |
| `Menus` | Interação com o usuário no console |
| `Main` | Ponto de entrada da aplicação |

---

## Solução de problemas

| Sintoma | Causa provável e solução |
|---|---|
| `No suitable driver found for jdbc:sqlite:...` ou `ClassNotFoundException: org.sqlite.JDBC` | O `.jar` não está no classpath. Confira se ele está em `lib/` e se o comando usa `-cp "out:lib/*"` (Linux/macOS) ou `-cp "out;lib/*"` (Windows). |
| Erro de classe não encontrada logo ao iniciar | Confira o separador do classpath (`:` no Linux/macOS, `;` no Windows) e se o projeto foi compilado (existe a pasta `out/`). |
| Erro ao carregar a biblioteca nativa do SQLite | Possivelmente foi baixado o `-without-natives.jar` ou o `.jar` foi extraído. Use o `.jar` completo, sem extrair. |
| `javac` não é reconhecido | Apenas o JRE está instalado, ou o JDK não está no `PATH`. Instale o JDK e reabra o terminal. |
| Os dados "sumiram" | O programa foi executado a partir de outra pasta e um novo `booktrack.db` foi criado. Execute sempre a partir da raiz do projeto. |
| `Não foi possível iniciar o banco de dados` | A pasta não permite escrita, ou o `booktrack.db` está corrompido. Verifique as permissões ou apague o arquivo e tente novamente. |
| Acentos aparecem trocados no terminal do Windows | Execute `chcp 65001` antes de rodar o programa. É só uma questão de exibição. |
| O terminal do Windows reclama de `lib/*` | Mantenha as aspas no argumento: `-cp "out;lib/*"`. |

---

## Limitações conhecidas

Por se tratar de um projeto acadêmico, existem algumas simplificações:

- As **senhas são armazenadas em texto puro** no banco, sem criptografia ou hash. Isso não é adequado para um sistema em produção.
- As **contas dos funcionários são fixas no código**.
- Cada tipo de registro tem limite de **100 itens**.
- Não há multas, renovação de empréstimos nem reservas.
- A interface é exclusivamente de console, para um usuário por vez.
- Não há testes automatizados.