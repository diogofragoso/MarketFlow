# Guia Rápido Anti-Erros — Visual Studio 2022 + XAMPP (MySQL/MariaDB)

Checklist direto para configurar, editar telas no Designer, depurar e publicar o **MarketFlow** sem travamentos.

## 1. Preparação do Ambiente e do Banco
1. **Visual Studio 2022 (v17.8+):** no *Visual Studio Installer*, clique em **Modificar** e confirme a carga **Desenvolvimento para desktop com .NET** e o **.NET 8 SDK**. Confirme `dotnet --list-sdks` no terminal e abra `MarketFlow.sln`.
2. **XAMPP Control Panel:** clique em **Start** em **MySQL** e **Apache**.
   - **Apache** serve apenas o painel web **phpMyAdmin** (`http://localhost/phpmyadmin`).
   - **MySQL** é o banco onde o `MarketFlowApp` conecta (anote a porta na coluna **Port(s)**, normalmente `3306`).
3. **Scripts SQL no phpMyAdmin (executar uma vez em ordem):**
   - Copie [000-setup-banco-usuario.sql](../database/000-setup-banco-usuario.sql), troque `TROQUE_ESTA_SENHA` nas duas linhas (`'127.0.0.1'` e `'localhost'`) e execute na aba **SQL** como administrador.
   - Importe [001-usuarios.sql](../database/001-usuarios.sql), [002-produtos-estoque.sql](../database/002-produtos-estoque.sql) e [003-vendas.sql](../database/003-vendas.sql). O script [004-seed-laboratorio-opcional.sql](../database/004-seed-laboratorio-opcional.sql) é opcional.
4. **Arquivo `appsettings.local.json`:**
   - Copie [appsettings.example.json](../src/MarketFlowApp/appsettings.example.json) para `src/MarketFlowApp/appsettings.local.json`, preencha sua senha e confira `Port` e `SslMode=None;DateTimeKind=Utc;`.
   - Se criar o arquivo manualmente em um projeto novo do VS 2022, selecione `appsettings.local.json` → pressione **`F4`** → defina **Copiar para Diretório de Saída = `Copiar se for mais novo`**.
   - Senhas com `;` ou `"` devem ser escapadas na connection string e no JSON.

## 2. Primeiro Administrador pelo Visual Studio 2022

1. Pressione **F5**. Com o MySQL conectado e a tabela `usuario` vazia, a janela muda para **Primeiro acesso**.
2. Escolha um usuário de 3 a 50 caracteres, usando letras sem acento, números ou ponto. Digite uma senha de 6 a 128 caracteres duas vezes e clique em **Criar administrador**.
3. O menu administrativo abre automaticamente. Use **Usuários** para cadastrar a conta de caixa. Nas próximas aberturas, entre pela tela de login.
4. Se o painel mostrar um erro de conexão ou de tabela ausente, corrija o problema e clique em **Testar conexão** para continuar na mesma janela.

Se um perfil de depuração antigo ainda usa `--preparar-admin`, remova o argumento para abrir a sessão administrativa automaticamente.

## 3. Trabalhando com os 6 Formulários no Designer do VS 2022
- Selecione qualquer tela em `Views/` e pressione **`Shift+F7`** (Designer), **`F4`** (Propriedades / aba `⚡` Eventos) ou **`F7`** (Código C#).
- **Regra de ouro para herança (`FormBase`):** sempre compile (`Ctrl+Shift+B`) antes de abrir no Designer após alterar `FormBase.cs`, e mantenha em todos os formulários o construtor sem parâmetros `public FormX() { InitializeComponent(); ... }`.
- **Regra de ouro para `DataGridView`:** a propriedade `AutoGenerateColumns = false` **não aparece no `F4`** e é removida se colocada no `.Designer.cs`; por isso ela é definida no construtor do `.cs` logo após `InitializeComponent()`.

## 4. Publicação Autocontida pelo Visual Studio 2022
1. Clique direito em **`MarketFlowApp`** → **Publicar...** → **Pasta** (`artifacts\publish`).
2. Clique em **Mostrar todas as configurações** e selecione: **Release**, **`net8.0-windows`**, **Autocontido** (*Self-contained*) e **`win-x64`** → **Salvar** → **Publicar**.
3. Copie a **pasta inteira** (nunca apenas o `.exe`), confira que `appsettings.local.json` não foi publicado junto e crie o arquivo local (ou `MARKETFLOW_DB`) na máquina de destino ao lado de `MarketFlowApp.exe`.

## 5. Diagnóstico Rápido de Problemas Frequentes

| Sintoma | Causa provável e solução |
| --- | --- |
| **SDK ou framework indisponível** | Instale a carga *Desenvolvimento para desktop com .NET* e o .NET 8 SDK no Visual Studio Installer. |
| **MySQL parado ou conexão recusada** | Inicie **MySQL** no XAMPP Control Panel e verifique se `Port` no JSON coincide com a coluna **Port(s)**. |
| **Acesso negado (`1045`)** | Confira senha, usuário `marketflow_app` e execute novamente `000-setup-banco-usuario.sql` (autorizando `127.0.0.1` e `localhost`). |
| **"Copie appsettings.example.json..." mesmo com arquivo criado** | Defina **Copiar para Diretório de Saída = `Copiar se for mais novo`** nas propriedades (`F4`) de `appsettings.local.json`. |
| **Alteração no JSON ignorada** | Verifique se a variável `MARKETFLOW_DB` está definida no Windows (ela tem prioridade). Ao editar variáveis no Windows, reabra o VS 2022. |
| **Colunas duplicadas na `DataGridView`** | Confirme `dgvX.AutoGenerateColumns = false;` no construtor do `.cs` logo após `InitializeComponent()`. |
| **Designer não abre** | Compile (`Ctrl+Shift+B`), confirme o mesmo `namespace` no `.cs` e `.Designer.cs` e preserve o construtor vazio. |
| **Venda pendente após queda do MySQL** | Mantenha `FormCaixa` aberto, religue o MySQL no XAMPP e clique em **Retomar tentativa** (mesmo `Guid`). |
