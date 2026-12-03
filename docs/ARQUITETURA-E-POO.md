# Arquitetura e orientação a objetos

```mermaid
flowchart LR
    V["Views: seis formulários"] --> S["Services: autenticação, autorização e casos de uso"]
    S --> R["Repositories: contratos e SQL parametrizado"]
    S --> M["Models: entidades, pagamentos e DTOs"]
    R --> M
    R --> I["Infrastructure: configuração e origem de dados"]
    I --> DB[("MariaDB / MySQL · InnoDB")]
    F["Fakes em memória"] -. implementam .-> R
```

`Program.cs` monta as dependências e abre uma janela principal por sessão. Cada serviço recebe o contrato de repositório no construtor. O domínio valida o estado e os serviços exigem a sessão autorizada. O banco mantém restrições e transações. `FormBase` define a configuração visual compartilhada e cada `.Designer.cs` contém `InitializeComponent` e a ligação dos eventos.

```mermaid
classDiagram
    EntidadeBase <|-- Produto
    EntidadeBase <|-- Usuario
    EntidadeBase <|-- Venda
    Carrinho "1" *-- "*" ItemCarrinho
    Venda "1" *-- "1..*" ItemVenda
    IFormaPagamento <|.. PagamentoDinheiro
    IFormaPagamento <|.. PagamentoPixSimulado
    Form <|-- FormBase
    class EntidadeBase {
        <<abstract>>
        +int Id
        +bool EhNovo
    }
    class IFormaPagamento {
        <<interface>>
        +ValidarPagamento(totalVenda, valorInformado)
        +CalcularTroco(totalVenda, valorInformado)
    }
```

- `Produto.AtualizarCadastro` valida todos os candidatos antes de alterá-los. `Carrinho` preserva o saldo real do banco e agrupa quantidades por ID com `checked`.
- `IFormaPagamento` aplica a regra de dinheiro ou PIX simulado usando o total recalculado na transação. Dinheiro permite troco. PIX exige o valor exato.
- `SessaoUsuario`, `PedidoItemDto`, `VendaConfirmadaDto` e `ResumoVendaDto` transportam dados. A sessão não contém a senha nem o hash.

```mermaid
erDiagram
    USUARIO ||--o{ MOVIMENTO_ESTOQUE : registra
    USUARIO ||--o{ VENDA : opera
    PRODUTO ||--o{ MOVIMENTO_ESTOQUE : audita
    PRODUTO ||--o{ VENDA_ITEM : identifica
    VENDA ||--|{ VENDA_ITEM : contem
```

`Reposicao` incrementa estoque e grava movimento positivo na mesma transação. A venda obtém `GET_LOCK` por operação, recupera uma eventual confirmação anterior e bloqueia produtos com `FOR UPDATE` em ordem de ID. Cabeçalho, itens com nome e preço históricos, saldo e movimentos negativos são confirmados no mesmo commit. A aplicação libera o bloqueio nomeado depois de encerrar a transação. O relatório consulta `[inicioUtc, fimExclusivoUtc)` sobre datas persistidas com `UTC_TIMESTAMP(6)`.
