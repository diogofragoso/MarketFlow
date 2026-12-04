# Plano de Engenharia e Alinhamento Didático — Projeto MarketFlow (Visual Studio 2022 + MySQL/XAMPP)

Este documento estabelece o planejamento completo para conceber o software real **MarketFlow** neste repositório (`MarketFlow`) e alinhar **100% de ponta a ponta** o material orientador (`roteiro_de_aprendizagem_C-sharp`), garantindo uma **trilha linear, segura, didática e livre de erros** para estudantes iniciantes utilizando **Visual Studio 2022** e **MySQL/MariaDB via XAMPP**.

---

## 1. Diagnóstico do Material Atual: O Que Preservar e O Que Corrigir

A análise detalhada do repositório de apoio (`README.md`, `PLANO-DE-AULAS.md`, `ANALISE-PEDAGOGICA.md`, `INTEGRACAO-MYSQL-XAMPP.md` e código em `src/`) revelou uma base pedagógica excelente (progressão em 25 aulas de 3h30, atividades por conceito `A01`–`A25`, segurança com hash/salt, transações ACID e testes com Fakes), mas identificou **6 bloqueios e rupturas críticas** que fariam um estudante iniciante travar no Visual Studio 2022 + XAMPP:

| # | Problema Encontrado no Material Atual | Impacto no Estudante Iniciante | Solução Definitiva no Novo Planejamento |
| :--- | :--- | :--- | :--- |
| **1** | **Incompatibilidade de SDK com o VS 2022:** `SupermercadoApp.csproj` e `global.json` usam `net10.0-windows` e citam VS 2026 (`src/README.md`). | O **Visual Studio 2022** não suporta `.NET 10` (erro imediato `NETSDK1045` ao abrir ou compilar). | Padronizar **`.NET 8.0` (`net8.0-windows`)** — o SDK LTS nativo do Visual Studio 2022 — com pacotes NuGet compatíveis (`MySqlConnector 2.6.x` e `Microsoft.Extensions.Identity.Core 8.0.x`). |
| **2** | **Banco de Dados Invertido:** As Aulas 12 a 25 usam **Neon PostgreSQL (`Npgsql`)** como código principal e jogam o **MySQL/XAMPP** para um guia lateral (`INTEGRACAO-MYSQL-XAMPP.md`). | O iniciante precisa "traduzir" mentalmente `Npgsql`, `ILIKE`, `RETURNING id`, `23505` e `pg_advisory_xact_lock` para MySQL a cada aula, gerando erros constantes de sintaxe. | Tornar **MySQL/MariaDB via XAMPP (`MySqlConnector`)** a **trilha principal nativa** nas Aulas 12–25 e em 100% do repositório `MarketFlow`. |
| **3** | **Identidade Fragmentada:** O título fala em *MarketFlow*, mas a solução e o código usam `Supermercado.sln`, `SupermercadoApp` e `SUPERMERCADO_DB` (`09-Configuracao-Ambiente.md`). | Confusão entre nomes de pastas, namespaces (`CS0246`), banco e arquivos do repositório real. | Padronizar 100% para **`MarketFlow.sln`**, **`MarketFlowApp`**, banco **`marketflow_db`** e configuração **`appsettings.local.json` / `MARKETFLOW_DB`**. |
| **4** | **Ruptura Didática de POO:** As Aulas 04–07 ensinam `class`, `private set`, construtores validados e métodos; na Aula 14/16 (`16-Modelo-de-Produtos.md`), as entidades viram `record` anêmico de 1 linha e construtores primários C# 12. | O iniciante não enxerga onde aplicar o encapsulamento, a herança e o polimorfismo que acabou de estudar; regras ficam soltas fora das classes. | Adotar **POO Clássica, Limpa e Encapsulada (Domínio Rico Didático)**: entidades como `class` herdando de `EntidadeBase`, construtores validando estado, `private set`, métodos de domínio claros, polimorfismo real em `IFormaPagamento` e `record` restrito a DTOs de leitura/sessão. |
| **5** | **Abandono do Designer do VS 2022:** A Aula 11 (`11-Criando-Interface-Login.md`) usa o Designer visual, mas da Aula 15 em diante (`FormProdutos.cs`) as telas são criadas via código puro em `Ui.cs`. | Ao dar duplo clique nas telas no VS 2022 (`Shift+F7`), o Designer abre vazio ou falha; o aluno não pratica a ferramenta visual padrão do VS 2022. | Construir **todas as 6 telas do MarketFlow com `partial class` + `.Designer.cs` (`InitializeComponent()`)**, 100% editáveis e visíveis no **Designer do Visual Studio 2022**, mantendo helper apenas para tratamento assíncrono de erros. |
| **6** | **Fricção na Configuração Inicial do Banco:** Depender exclusivamente de variável de ambiente do Windows exige reiniciar o VS 2022 e dá erro genérico quando o XAMPP está parado (`13-Conectando-Banco-Dados.md`). | Metade da turma trava na Aula 13 por esquecer de reiniciar a IDE ou esquecer de clicar em *Start* no MySQL do XAMPP. | Suportar **`appsettings.local.json`** local (ignorado no Git, com `appsettings.example.json` versionado) + override por variável `MARKETFLOW_DB`, e **diagnóstico inteligente** traduzindo erros de porta/XAMPP desligado em instruções claras em português. |

> [!IMPORTANT]
> **Regra de Ouro do Alinhamento 1:1:** Todo nome de classe, propriedade, método, parâmetro, controle de tela (`txtCodigo`, `numPreco`, `dgvProdutos`), tabela SQL e pacote NuGet existente no repositório `MarketFlow` será **idêntico letra por letra** ao explicado nos capítulos do repositório `roteiro_de_aprendizagem_C-sharp`.

---

## 2. Arquitetura Técnica Oficial do Projeto `MarketFlow`

### 2.1 Stack Padronizada (Trilha Segura no Laboratório e em Casa)
- **IDE Oficial:** Microsoft **Visual Studio 2022 Community** (v17.8 ou superior) com a carga de trabalho **Desenvolvimento para desktop com .NET**.
- **Framework Alvo:** **`.NET 8.0 Windows` (`net8.0-windows`)** com `UseWindowsForms=true`, `Nullable=enable` e `ImplicitUsings=enable`.
- **Banco de Dados Oficial:** **MySQL / MariaDB (10.4+)** executado localmente via **XAMPP Control Panel** (porta padrão `3306`) e inspecionado via **phpMyAdmin** (`http://localhost/phpmyadmin`).
- **Pacotes NuGet (Apenas 2 pacotes oficiais e estáveis no `MarketFlowApp`):**
  1. `MySqlConnector` (v2.6.2) — driver assíncrono para MySQL e MariaDB. A versão inclui a correção registrada no [aviso GHSA-473q-m89c-ghf8](https://github.com/advisories/GHSA-473q-m89c-ghf8).
  2. `Microsoft.Extensions.Identity.Core` (v8.0.34) — exclusivamente para `PasswordHasher<string>` (PBKDF2 com *salt* criptográfico automático).
  - *Configuração JSON:* leitura via `System.Text.Json` nativo do `.NET 8`, sem dependências externas adicionais.

### 2.2 Estrutura de Pastas do Repositório `MarketFlow`

```text
MarketFlow/
├── .gitignore                              # Ignora bin/, obj/, .vs/, publish/ e appsettings.local.json
├── README.md                               # Guia completo de instalação (VS 2022 + XAMPP), arquitetura e execução
├── PLANO-PROJETO-MARKETFLOW.md             # Este documento diretor de planejamento e alinhamento
├── MarketFlow.sln                          # Solução oficial do Visual Studio 2022
├── docs/
│   ├── ARQUITETURA-E-POO.md                # Mapa visual das camadas, diagramas UML/ER e decisões de POO
│   └── GUIA-RAPIDO-XAMPP-VS2022.md         # Checklist passo a passo anti-erros para o estudante
├── database/
│   ├── 000-setup-banco-usuario.sql         # Cria banco marketflow_db (utf8mb4_bin) e usuário marketflow_app
│   ├── 001-usuarios.sql                    # Tabela usuario (Aula 12)
│   ├── 002-produtos-estoque.sql            # Tabelas produto e movimento_estoque (Aula 16)
│   ├── 003-vendas.sql                      # Tabelas venda e venda_item (Aula 21)
│   └── 004-seed-laboratorio-opcional.sql   # Produtos iniciais opcionais para testes rápidos de consulta
├── src/
│   └── MarketFlowApp/                      # Projeto Windows Forms (.NET 8)
│       ├── MarketFlowApp.csproj
│       ├── Program.cs                      # Ponto de entrada e Composição Manual de Dependências (DI)
│       ├── appsettings.example.json        # Modelo versionado de configuração do MySQL/XAMPP
│       ├── Models/                         # Camada de Domínio (Entidades POO, Enums, Pagamentos e DTOs)
│       │   ├── EntidadeBase.cs             # Classe abstrata base (Id, EhNovo) -> Herança real
│       │   ├── PerfilUsuario.cs            # Enum (Administrador, Caixa)
│       │   ├── Usuario.cs                  # Entidade encapsulada de usuário
│       │   ├── Produto.cs                  # Entidade encapsulada (validações, ativar/inativar, estoque)
│       │   ├── MovimentoEstoque.cs         # Entidade de histórico/auditoria (+ entrada / - saída)
│       │   ├── ItemCarrinho.cs             # Item no carrinho em memória com Subtotal calculado
│       │   ├── Carrinho.cs                 # Agregador em memória (AsReadOnly, agrupamento seguro)
│       │   ├── Venda.cs                    # Entidade raiz da venda com composição de ItemVenda
│       │   ├── ItemVenda.cs                # Snapshot histórico (nome e preço congelados no ato da venda)
│       │   ├── RegraVendaException.cs      # Exceção específica para recusas conhecidas antes do commit
│       │   ├── Pagamentos/                 # Polimorfismo real aplicado ao PDV (Aula 07 -> Aula 22)
│       │   │   ├── IFormaPagamento.cs      # Interface (Validar, CalcularTroco, Descricao)
│       │   │   ├── PagamentoDinheiro.cs    # Exige recebido >= total e calcula troco
│       │   │   └── PagamentoPixSimulado.cs # Valor exato = total, troco R$ 0,00
│       │   └── Dtos/                       # Records imutáveis de transporte (onde record faz sentido!)
│       │       ├── SessaoUsuario.cs        # Dados seguros do usuário logado (sem senha/hash!)
│       │       ├── PedidoItemDto.cs        # Par (ProdutoId, Quantidade) enviado ao banco
│       │       ├── VendaConfirmadaDto.cs   # Retorno transacional da venda confirmada
│       │       └── ResumoVendaDto.cs       # Linha projetada do relatório por período
│       ├── Repositories/                   # Contratos (Interfaces) + Persistência SQL MySQL/MariaDB
│       │   ├── IUsuarioRepository.cs
│       │   ├── UsuarioRepository.cs        # MySqlConnector parametrizado
│       │   ├── IProdutoRepository.cs
│       │   ├── ProdutoRepository.cs        # CRUD + Reposição transacional atômica
│       │   ├── IVendaRepository.cs
│       │   └── VendaRepository.cs          # Transação ACID + FOR UPDATE + GET_LOCK/RELEASE_LOCK
│       ├── Services/                       # Regras de Negócio, Casos de Uso e Autorização
│       │   ├── AutorizacaoService.cs       # Guardião de perfil (ExigirAdministrador / ExigirCaixa)
│       │   ├── AutenticacaoService.cs      # Hash + Salt (PasswordHasher), login e 1º admin
│       │   ├── ProdutoService.cs           # Orquestração de cadastro, busca, inativação e reposição
│       │   └── VendaService.cs             # Orquestração de PDV, idempotência e relatório UTC
│       ├── Infrastructure/                 # Configuração técnica, fábrica de Pool MySQL e bloqueios
│       │   ├── ConfiguracaoBanco.cs        # Lê appsettings.local.json ou variável MARKETFLOW_DB
│       │   ├── BancoDados.cs               # Cria MySqlDataSource e testa conexão com diagnóstico claro
│       │   └── BloqueioNomeado.cs          # Protocolo GET_LOCK / RELEASE_LOCK com ClearPool seguro
│       └── Views/                          # Camada Visual Windows Forms (100% compatível com Designer!)
│           ├── Helpers/
│           │   └── ExecutorSeguroUi.cs     # Tratamento centralizado de exceções e erro MySQL 1062
│           ├── FormBase.cs                 # Classe base visual (fonte Segoe UI, posição, ícone/título)
│           ├── FormLogin.cs                # + FormLogin.Designer.cs
│           ├── FormMenuAdmin.cs            # + FormMenuAdmin.Designer.cs
│           ├── FormProdutos.cs             # + FormProdutos.Designer.cs (CRUD + Reposição)
│           ├── FormCaixa.cs                # + FormCaixa.Designer.cs (PDV, Carrinho, Troco/PIX, Estados)
│           ├── FormRelatorioVendas.cs      # + FormRelatorioVendas.Designer.cs (Filtro UTC + Totais)
│           └── FormUsuarios.cs             # + FormUsuarios.Designer.cs (Gestão de contas com ComboBox)
└── tests/
    └── MarketFlowApp.Verificacoes/         # Console App (.NET 8) de Testes Automatizados Offline com Fakes
        ├── MarketFlowApp.Verificacoes.csproj
        ├── Fakes/                          # Implementações em memória de I...Repository (Polimorfismo!)
        │   ├── FakeUsuarioRepository.cs
        │   ├── FakeProdutoRepository.cs
        │   └── FakeVendaRepository.cs
        ├── VerificacaoMariaDb.cs           # Runner opt-in (--integracao) de concorrência/rollback no MySQL
        └── Program.cs                      # Suíte didática autoexplicativa de asserções de domínio e serviço
```

---

## 3. Modelagem Orientada a Objetos (Melhores Práticas + Didática)

Para que o estudante iniciante compreenda **por que POO existe** e veja na prática **todos os 4 pilares** (Abstração, Encapsulamento, Herança e Polimorfismo) conectados às Aulas 04–07, o `MarketFlow` seguirá regras claras de design:

```mermaid
classDiagram
    class EntidadeBase {
        <<abstract>>
        +int Id
        +bool EhNovo
    }
    class Produto {
        +string Codigo
        +string Nome
        +decimal Preco
        +int Estoque
        +bool Ativo
        +AtualizarCadastro(string codigo, string nome, decimal preco) void
        +Inativar() void
        +GarantirDisponibilidade(int quantidade) void
    }
    class Usuario {
        +string Username
        +string SenhaHash
        +PerfilUsuario Perfil
    }
    class IFormaPagamento {
        <<interface>>
        +string NomeExibicao
        +ValidarPagamento(decimal totalVenda, decimal valorInformado) void
        +CalcularTroco(decimal totalVenda, decimal valorInformado) decimal
    }
    class PagamentoDinheiro {
        +ValidarPagamento(decimal totalVenda, decimal valorInformado) void
        +CalcularTroco(decimal totalVenda, decimal valorInformado) decimal
    }
    class PagamentoPixSimulado {
        +ValidarPagamento(decimal totalVenda, decimal valorInformado) void
        +CalcularTroco(decimal totalVenda, decimal valorInformado) decimal
    }

    EntidadeBase <|-- Produto
    EntidadeBase <|-- Usuario
    IFormaPagamento <|.. PagamentoDinheiro
    IFormaPagamento <|.. PagamentoPixSimulado
```

### Como cada pilar de POO será ensinado com exemplos práticos no MarketFlow:
1. **Abstração:** `Produto`, `Usuario`, `Carrinho` e `ItemVenda` modelam exatamente o vocabulário de um supermercado real (sem misturar SQL nem `TextBox` dentro das entidades).
2. **Encapsulamento Forte (Invariantes no Domínio):**
   - Propriedades usam `{ get; private set; }` e coleções internas usam `private readonly List<ItemCarrinho> _itens = new();` expostas como `IReadOnlyList<ItemCarrinho>`.
   - Construtor de `Produto` valida imediatamente código (1–30 chars), nome (2–120 chars) e preço (`> 0`, `<= 99.999.999,99` e máximo de 2 casas decimais). Assim, **é impossível instanciar um `Produto` inválido** em qualquer lugar do software!
3. **Herança com Propósito Real (Sem Herança Artificial):**
   - No Domínio: `EntidadeBase` compartilha identidade (`Id` e `EhNovo`) entre as entidades persistidas.
   - Na Interface Gráfica: `FormBase : Form` padroniza `Font = Segoe UI, 10pt`, `StartPosition = CenterScreen` e cores/atalhos visuais para todas as janelas do sistema.
4. **Polimorfismo e Contratos (`interface`):**
   - **Nos Dados:** `ProdutoService`, `AutenticacaoService` e `VendaService` dependem **exclusivamente** de `IProdutoRepository`, `IUsuarioRepository` e `IVendaRepository` injetados via construtor explícito — permitindo rodar os serviços com MySQL (`ProdutoRepository`) ou em memória (`FakeProdutoRepository`).
   - **Na Regra de Pagamento do Caixa:** `IFormaPagamento` implementada por `PagamentoDinheiro` (exige valor recebido >= total e calcula troco) e `PagamentoPixSimulado` (pagamento instantâneo simulado no valor exato, troco zero), selecionada no `FormCaixa` sem `if/else` espalhado!
5. **Quando usar `class` vs `record` (Lição explícita na Aula 14):**
   - **Entidades (`class`):** possuem ciclo de vida, identidade (`Id`) e métodos que protegem a mudança de estado (`Produto`, `Carrinho`).
   - **DTOs (`record`):** envelopes lacrados e imutáveis apenas para transportar dados entre camadas sem expor segredos (ex.: `SessaoUsuario` transporta `Id`, `Username` e `Perfil`, garantindo que `SenhaHash` jamais saia da camada de autenticação).

---

## 4. Engenharia do Banco de Dados MySQL / MariaDB no XAMPP

O esquema relacional em `database/` foi desenhado especificamente para o motor **InnoDB** do MySQL 8.0+ / MariaDB 10.4+ (padrão do XAMPP):

```mermaid
erDiagram
    USUARIO ||--o{ MOVIMENTO_ESTOQUE : "registra"
    USUARIO ||--o{ VENDA : "opera"
    PRODUTO ||--o{ MOVIMENTO_ESTOQUE : "audita"
    PRODUTO ||--o{ VENDA_ITEM : "compoe"
    VENDA ||--|{ VENDA_ITEM : "contem"

    USUARIO {
        int id PK
        varchar username UK
        text senha_hash
        varchar perfil
    }
    PRODUTO {
        int id PK
        varchar codigo UK
        varchar nome
        decimal preco
        int estoque
        tinyint ativo
    }
    MOVIMENTO_ESTOQUE {
        bigint id PK
        int produto_id FK
        int usuario_id FK
        int quantidade
        varchar motivo
        datetime criado_em
    }
    VENDA {
        int id PK
        char operacao UK
        int usuario_id FK
        varchar forma_pagamento
        datetime criado_em
        decimal total
        decimal recebido
    }
    VENDA_ITEM {
        int venda_id PK,FK
        int produto_id PK,FK
        varchar nome
        int quantidade
        decimal preco_unitario
    }
```

### Garantias Técnicas Nativas para MySQL/MariaDB no XAMPP:
- **Charset e Collation (`utf8mb4` / `utf8mb4_bin`):** acentuação completa do português + sensibilidade a maiúsculas/minúsculas nas constraints `CHECK (username = LOWER(username))`, usando `LOWER(nome) LIKE LOWER(@busca)` nas consultas parciais.
- **Transações Reais em `InnoDB`:**
  - **Reposição (`ProdutoRepository.ReporEstoqueAsync`):** `UPDATE produto SET estoque = estoque + @qtd WHERE id = @id AND ativo = 1` + `INSERT INTO movimento_estoque` na mesma `MySqlTransaction`.
  - **Venda (`VendaRepository.FinalizarVendaAsync`):**
    1. Bloqueio nomeado `SELECT GET_LOCK(@chaveLock, 10)` para serializar cliques repetidos com o mesmo `Guid` de operação;
    2. `BeginTransactionAsync()`;
    3. Checagem de idempotência (`WHERE operacao = @operacao`);
    4. Bloqueio pessimista de estoque ordenado por ID (`SELECT ... FROM produto WHERE id = @id FOR UPDATE` — anti-deadlock e anti-estoque negativo);
    5. Gravação do cabeçalho lendo `checked((int)cmd.LastInsertedId)`;
    6. Gravação de `venda_item` (snapshot histórico), baixa de `produto.estoque` e registro negativo em `movimento_estoque`;
    7. `CommitAsync()` no `try` e `SELECT RELEASE_LOCK(@chaveLock)` garantido no `finally` (com `MySqlConnection.ClearPool` em caso de falha de socket).
- **Datas em UTC (`UTC_TIMESTAMP(6)` + `DateTimeKind=Utc` na Connection String):** garante que o relatório da Aula 23 funcione com intervalo semiaberto `[inicioUtc, fimExclusivoUtc)` sem perder vendas registradas nos últimos milissegundos do dia.

---

## 5. Padronização das Telas no Designer do Visual Studio 2022

Diferente da referência antiga (que desenhava formulários apenas por código em `Ui.cs`), **todas as telas terão arquivos `.Designer.cs` limpos e estruturados** para que o estudante abra com `Shift+F7` no Visual Studio 2022 e enxergue cada componente na tela:

| Formulário | Perfil | Controles Principais Padronizados no Designer | Conceito Didático Principal |
| :--- | :--- | :--- | :--- |
| **`FormLogin`** | Público / Inicial | `txtUsuario`, `txtSenha`, `pnlConfirmacao`, `txtConfirmarSenha`, `btnEntrar`, `btnTestarConexao`, `lblStatusConexao` | `AcceptButton`, `TabIndex`, `DialogResult.OK` e primeiro acesso automático com a tabela vazia |
| **`FormMenuAdmin`** | Administrador | `lblBoasVindas`, `btnProdutos`, `btnUsuarios`, `btnRelatorio`, `btnSair` | Navegação modal (`using` + `ShowDialog`), troca limpa de sessão |
| **`FormProdutos`** | Administrador | `txtBusca`, `btnBuscar`, `dgvProdutos`, `txtCodigo`, `txtNome`, `numPreco`, `btnNovo`, `btnEditar`, `btnSalvar`, `btnInativar`, `numQtdReposicao`, `btnRepor` | CRUD completo, `DataBoundItem`, evento `Shown`, erro `1062` (duplicidade) e reposição transacional |
| **`FormCaixa`** | Caixa | `pnlEdicao`, `txtCodigoProduto`, `numQuantidade`, `btnAdicionar`, `dgvCarrinho`, `btnRemoverItem`, `btnCancelarVenda`, `cmbFormaPagamento`, `numValorRecebido`, `lblTotal`, `lblTrocoPrevisto`, `lblStatusOperacao`, `btnFinalizarVenda` | PDV real, `Carrinho` na RAM, polimorfismo `IFormaPagamento`, máquina de estados de rede e `FormClosing` |
| **`FormRelatorioVendas`** | Administrador | `dtpDataInicial`, `dtpDataFinal`, `btnConsultar`, `dgvVendas`, `lblQuantidadeVendas`, `lblFaturamentoTotal` | Conversão Local -> UTC, intervalo semiaberto, `JOIN` e projeção para grade |
| **`FormUsuarios`** | Administrador | `txtNovoUsuario`, `txtNovaSenha`, `cmbPerfil` (`DropDownList`), `btnCadastrar` | Vinculação de `ComboBox` com `Enum`, reuso de `AutenticacaoService` |

---

## 6. Mapa de Adaptação e Melhoria da Trilha Didática (`roteiro_de_aprendizagem_C-sharp`)

Mantemos a estrutura de **25 aulas (6 módulos — 87h30)**, refinando e alinhando os capítulos para que **não haja nenhuma contradição** entre apostila e software:

```mermaid
flowchart TD
    M1["Módulo 1 (Aulas 01-03): Lógica, Tipos, TryParse, Métodos e Depuração no VS 2022"] --> M2["Módulo 2 (Aulas 04-07): POO Completa (Classes, Encapsulamento, Composição, Interfaces, Herança e Polimorfismo)"]
    M2 --> M3["Módulo 3 (Aulas 08-11): Arquitetura 5 Camadas, Solução MarketFlow (.NET 8), Catálogo WFA e FormLogin no Designer"]
    M3 --> M4["Módulo 4 (Aulas 12-15): XAMPP/MySQL Nativo, MySqlConnector Async, Hash+Salt, EntidadeBase e Menus no Designer"]
    M4 --> M5["Módulo 5 (Aulas 16-22): Domínio Rico de Produto, CRUD WFA no Designer, Estoque Transacional, Carrinho, Venda MySQL e Polimorfismo no Caixa"]
    M5 --> M6["Módulo 6 (Aulas 23-25): Relatório UTC no MySQL, Gestão de Usuários, Testes Automatizados com Fakes e Publicação .exe"]
```

### Detalhamento das Atualizações no Material de Apoio (`roteiro_de_aprendizagem_C-sharp`):
1. **Módulos 1 e 2 (Aulas 01 a 07):**
   - Revisão fina para garantir que todos os exemplos rodem em `.NET 8` no Visual Studio 2022 e que os exemplos de POO (Aulas 04–07: `Produto`, `EntidadeBase`, `ItemCarrinho`, `IFormaPagamento`) antecipem exatamente os conceitos que entrarão no `MarketFlow`.
2. **Módulo 3 (Aulas 08 a 11):**
   - **Aula 08:** Alinhar diagramas e exemplos de injeção manual para a nomenclatura `MarketFlow`.
   - **Aula 09:** Atualizar criação da solução para **`MarketFlow.sln`** e projeto **`MarketFlowApp`** em **`.NET 8.0 (Suporte de Longo Prazo)`** no Visual Studio 2022.
   - **Aula 10 e 11:** Conectar o catálogo de controles WFA e o `FormLogin` diretamente à classe base `FormBase` e ao padrão de prefixos usado até a Aula 25.
3. **Módulo 4 (Aulas 12 a 15) — *Reescrita para MySQL/XAMPP Nativo e POO Clássica*:**
   - **Aula 12:** Instalação/inicialização segura do **XAMPP**, uso do **phpMyAdmin**, execução de `000-setup-banco-usuario.sql` e `001-usuarios.sql` (`InnoDB`, `AUTO_INCREMENT`, `utf8mb4_bin`, `CHECK`), mais laboratório prático com `CREATE TEMPORARY TABLE`.
   - **Aula 13:** Instalação do NuGet **`MySqlConnector`**, configuração guiada de **`appsettings.local.json`** (e variável `MARKETFLOW_DB`), construção de `ConfiguracaoBanco.cs` + `BancoDados.cs` (`MySqlDataSource`) e botão de diagnóstico assíncrono com mensagens traduzidas para falhas comuns do XAMPP.
   - **Aula 14:** Criação de `EntidadeBase`, `PerfilUsuario`, `Usuario` (classe encapsulada) e `SessaoUsuario` (`record` DTO — explicando a diferença entre Entidade e DTO), `UsuarioRepository` com `MySqlCommand` parametrizado, `AutenticacaoService` com `PasswordHasher` e criação do primeiro administrador na tela de login.
   - **Aula 15:** Construção de `AutorizacaoService`, `FormBase`, `FormMenuAdmin` e `FormCaixa` inicial **pelo Designer do Visual Studio 2022** (com tabela completa de controles e propriedades `F4` + código limpo) e laço de sessão no `Program.cs`.
4. **Módulo 5 (Aulas 16 a 22) — *CRUD de Produtos, Estoque e PDV em MySQL + Designer*:**
   - **Aula 16:** Script `002-produtos-estoque.sql` no phpMyAdmin; entidade encapsulada `Produto` (herdando de `EntidadeBase` com invariantes no construtor e métodos de negócio); `ProdutoService` e testes de fronteira com `FakeProdutoRepository`.
   - **Aula 17 e 18:** Construção visual de `FormProdutos` no Designer do VS 2022; consulta com `LOWER(nome) LIKE LOWER(@busca) LIMIT 200`; inclusão, edição via `DataBoundItem`, tratamento de código duplicado `MySqlException (Number == 1062)` em `ExecutorSeguroUi.cs` e inativação lógica.
   - **Aula 19:** Reposição de estoque em `ProdutoRepository` com `MySqlTransaction` (`estoque = estoque + @qtd` + `movimento_estoque`).
   - **Aula 20:** `ItemCarrinho` e `Carrinho` encapsulados na RAM conectados à grade do `FormCaixa`.
   - **Aula 21:** Script `003-vendas.sql`; `VendaRepository` em MySQL com `GET_LOCK`/`RELEASE_LOCK`, `SELECT ... FOR UPDATE` em ordem crescente de `ProdutoId`, `LastInsertedId`, snapshot em `venda_item` e ensaios reais de concorrência/rollback no XAMPP.
   - **Aula 22:** Polimorfismo no PDV (`IFormaPagamento`: `PagamentoDinheiro` e `PagamentoPixSimulado`), máquina de estados de rede/tentativa pendente e proteção `FormClosing` no `FormCaixa`.
5. **Módulo 6 (Aulas 23 a 25) — *Relatórios, Usuários, Verificação e Entrega*:**
   - **Aula 23:** `FormRelatorioVendas` no Designer com `DateTimePicker`, `JOIN` no MySQL com `UTC_TIMESTAMP(6)` e intervalo semiaberto UTC.
   - **Aula 24:** `FormUsuarios` no Designer com `ComboBox` vinculado a `Enum.GetValues<PerfilUsuario>()` e finalização do `FormMenuAdmin`.
   - **Aula 25:** Projeto `MarketFlowApp.Verificacoes` (`.NET 8`), testes automatizados de regressão com Fakes (incluindo polimorfismo de pagamento, encapsulamento de `Produto`, `Carrinho` e serviços), roteiro manual em dupla no XAMPP e publicação do executável `MarketFlowApp.exe` (`win-x64` autocontido) pelo assistente do Visual Studio 2022.
6. **Documentos Complementares (`roteiro_de_aprendizagem_C-sharp`):**
   - Atualizar `README.md`, `PLANO-DE-AULAS.md`, `ATIVIDADES-POR-CONCEITO.md`, `CADERNO-DE-EVIDENCIAS.md`, `VALIDACAO-MANUAL.md` e a referência interna, garantindo zero referências órfãs a `net10.0`, `VS 2026` ou `SupermercadoApp`.

---

## 7. Cronograma de Execução (Fases de Construção e Verificação)

| Fase | Entregável | Como Será Validado Automaticamente |
| :--- | :--- | :--- |
| **Fase 1** | **Banco de Dados e Estrutura Base no Repositório `MarketFlow`:** `.gitignore`, `MarketFlow.sln`, scripts SQL MySQL/XAMPP (`000` a `004`), `appsettings.example.json` e camada `Infrastructure` (`ConfiguracaoBanco` + `BancoDados`). | Validação sintática dos scripts SQL MariaDB/MySQL e `dotnet build` limpo em `net8.0-windows`. |
| **Fase 2** | **Núcleo POO (`Models`), Contratos e Persistência MySQL (`Repositories`) + `Services`:** Entidades encapsuladas (`EntidadeBase`, `Usuario`, `Produto`, `Carrinho`, `Venda`), polimorfismo `IFormaPagamento`, DTOs, repositórios `MySqlConnector` completos e serviços de negócio/autorização. | Compilação com `Nullable=enable` e zero *warnings* no SDK `.NET 8.0`. |
| **Fase 3** | **Interface Windows Forms Completa (`Views` com `.Designer.cs`) + `Program.cs`:** Construção de `FormBase`, `ExecutorSeguroUi` e todos os 6 formulários com pares `.cs` e `.Designer.cs` fiéis ao Designer do Visual Studio 2022. | Build completo `Debug` e `Release` da aplicação `MarketFlowApp`. |
| **Fase 4** | **Suíte de Verificações (`MarketFlowApp.Verificacoes`) e Documentação do Repositório `MarketFlow`:** Testes executáveis offline cobrindo entidades POO, polimorfismo, carrinho, validações e autorização + `README.md` e guias em `docs/`. | Execução real de `dotnet run --project tests/MarketFlowApp.Verificacoes` com **100% das verificações aprovadas**. |
| **Fase 5** | **Alinhamento Completo do Material de Apoio (`roteiro_de_aprendizagem_C-sharp`):** Atualização sistemática das aulas, scripts, caderno de atividades e guias para refletir 1:1 o `MarketFlow` no VS 2022 (`.NET 8`) + MySQL/XAMPP + Designer + POO encapsulada. | Auditoria automatizada de consistência (nomes de classes/arquivos, links markdown, ausência de `net10.0`/VS 2026 e correspondência 1:1 com `MarketFlow`). |
