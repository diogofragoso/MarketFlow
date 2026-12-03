# MarketFlow — Sistema de Supermercado em C# (Visual Studio 2022 + MySQL/XAMPP)

Aplicativo desktop **Windows Forms (.NET 8)** para gestão de supermercado com **autenticação segura (hash + salt)**, separação por perfil (**Administrador** e **Caixa**), CRUD de produtos, reposição de estoque auditada por transação, frente de caixa (PDV) com polimorfismo de pagamento (**Dinheiro** com troco e **PIX simulado**) e relatório de vendas em UTC.

---

## Pré-requisitos do Ambiente

1. **Visual Studio 2022 Community** (v17.8 ou superior) com a carga de trabalho **Desenvolvimento para desktop com .NET** instalada no Visual Studio Installer.
2. **.NET 8 SDK** (confira em `Exibir → Terminal` com `dotnet --list-sdks`).
3. **XAMPP para Windows** (módulos **MySQL** para o banco e **Apache** para abrir o phpMyAdmin).

---

## Passo a Passo Completo para Executar no Visual Studio 2022 + XAMPP

1. **Iniciar o banco local no XAMPP:**
   - Abra o **XAMPP Control Panel** e clique em **Start** em **MySQL** e **Apache**.
   - Anote a porta de **MySQL** na coluna **Port(s)** (padrão `3306`) e abra `http://localhost/phpmyadmin`.
2. **Criar o banco, a conta técnica e as tabelas:**
   - Na aba **SQL** do phpMyAdmin (como administrador local), substitua `TROQUE_ESTA_SENHA` em uma cópia de [database/000-setup-banco-usuario.sql](database/000-setup-banco-usuario.sql) e execute (cria `marketflow_db` com `utf8mb4_bin` e concede `SELECT, INSERT, UPDATE` para `'marketflow_app'@'127.0.0.1'` e `'marketflow_app'@'localhost'`).
   - Em seguida, importe ou execute na ordem **uma única vez**: [001-usuarios.sql](database/001-usuarios.sql), [002-produtos-estoque.sql](database/002-produtos-estoque.sql) e [003-vendas.sql](database/003-vendas.sql). O script [004-seed-laboratorio-opcional.sql](database/004-seed-laboratorio-opcional.sql) adiciona 3 produtos iniciais com estoque zero para testes rápidos.
3. **Configurar a conexão local sem expor senha no Git:**
   - Copie [src/MarketFlowApp/appsettings.example.json](src/MarketFlowApp/appsettings.example.json) como **`src/MarketFlowApp/appsettings.local.json`** e troque `TROQUE_ESTA_SENHA` pela senha definida no passo 2 (ajuste `Port` se não for `3306`).
   - No Visual Studio 2022, confirme nas Propriedades (`F4`) de `appsettings.local.json` que **Copiar para Diretório de Saída** está como **`Copiar se for mais novo`** (já declarado no `.csproj` e ignorado pelo `.gitignore` e pela publicação).
   - *Opcional:* a variável de ambiente **`MARKETFLOW_DB`** tem precedência sobre o arquivo JSON.
4. **Criar o primeiro administrador (tabela `usuario` vazia):**
   - **Pelo Visual Studio 2022:** abra [MarketFlow.sln](MarketFlow.sln), clique direito em **`MarketFlowApp`** → **Propriedades** → **Depurar → Geral → Abrir interface do usuário de perfis de inicialização** → preencha **Argumentos da linha de comando** com **`--preparar-admin`** → pressione **`F5`**, crie a conta (senha de 12 a 128 caracteres), feche a janela e **apague `--preparar-admin`** antes do uso normal.
   - **Ou pelo terminal na raiz:** `dotnet run --project src/MarketFlowApp -- --preparar-admin`.
5. **Usar o sistema (`F5` no Visual Studio 2022):**
   - Entre como **Administrador** para cadastrar produtos, repor estoque, consultar relatórios e criar uma conta com perfil **Caixa**.
   - Clique em **Trocar usuário** e entre com a conta **Caixa** para montar o carrinho e finalizar vendas em Dinheiro ou PIX simulado.

---

## Perfis e Escopo Didático

| Perfil | Operações Permitidas |
| --- | --- |
| **Administrador** | Consultar, cadastrar, editar e inativar produtos; repor estoque com auditoria; cadastrar contas; consultar relatório de vendas por período UTC |
| **Caixa** | Buscar produtos por código exato, montar carrinho em memória e finalizar vendas em Dinheiro ou PIX simulado |

> **Limites explícitos:** pagamentos são simulados e o comprovante não possui valor fiscal. Em queda de rede durante a finalização, a tentativa pendente preserva o mesmo `Guid` enquanto a janela `FormCaixa` estiver aberta; em encerramento forçado, consulte o `Guid` exibido na barra de status diretamente na tabela `venda`.

---

## Compilar, Verificar e Publicar

```powershell
dotnet build MarketFlow.sln -c Release
dotnet run --project tests/MarketFlowApp.Verificacoes -c Release
dotnet publish src/MarketFlowApp -c Release -r win-x64 --self-contained true -o artifacts/publish
```

- A suíte `MarketFlowApp.Verificacoes` valida offline (com Fakes em memória) domínio POO, polimorfismo de pagamentos, serviços, configuração e construtores dos 6 formulários.
- Com um banco descartável vazio e `MARKETFLOW_DB` apontando para ele, `--integracao` executa testes reais de concorrência, idempotência e rollback no MariaDB/MySQL.

---

## Documentação Relacionada

- [Guia rápido do VS 2022 e do XAMPP](docs/GUIA-RAPIDO-XAMPP-VS2022.md)
- [Arquitetura em Camadas e POO](docs/ARQUITETURA-E-POO.md)
- [Plano Diretor do Projeto](PLANO-PROJETO-MARKETFLOW.md)
- [Trilha Didática de 25 Aulas](https://github.com/diogofragoso/roteiro_de_aprendizagem_C-sharp)
