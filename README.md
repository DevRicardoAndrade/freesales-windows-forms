# Sistema de Vendas

Sistema desktop de cadastro e vendas desenvolvido em **C# (.NET Framework) com Windows Forms** e banco de dados **SQLite**, como Projeto de Aplicação da faculdade.

A aplicação permite gerenciar usuários, cargos, produtos e tipos de produtos, além de registrar vendas e consultar os detalhes de cada uma.

---

## Funcionalidades

- **Login** com autenticação de usuários
- **Cadastro de usuários**
- **Cadastro de cargos** (funções dos usuários no sistema)
- **Cadastro de tipos de produtos** (categorias)
- **Cadastro de produtos**
- **Realização de vendas**
- **Consulta de vendas** com os detalhes de cada venda (itens, quantidades, valores, etc.)

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Uso |
|---|---|
| C# | Linguagem principal |
| .NET Framework | Plataforma da aplicação |
| Windows Forms (WinForms) | Interface gráfica |
| SQLite | Banco de dados local |
| Visual Studio | IDE de desenvolvimento |

---

##  Pré-requisitos

- Windows
- [Visual Studio](https://visualstudio.microsoft.com/) 2019 ou superior, com a carga de trabalho **Desenvolvimento para desktop com .NET**
- .NET Framework (versão definida no projeto, ex.: 4.7.2 ou 4.8)
- Pacote NuGet **System.Data.SQLite** (restaurado automaticamente ao compilar)

---

## 🚀 Como executar

1. Clone o repositório:
   ```bash
   git clone https://github.com/DevRicardoAndrade/freesales-windows-forms.git
   ```
2. Abra o arquivo `.sln` no Visual Studio.
3. Restaure os pacotes NuGet (*Ferramentas → Gerenciador de Pacotes NuGet → Restaurar Pacotes*), caso não seja feito automaticamente.
4. Compile a solução (`Ctrl + Shift + B`).
5. Execute o projeto (`F5`).

> O banco de dados SQLite é um arquivo local (`.db` / `.sqlite`). Verifique se o caminho da *connection string* aponta para o arquivo correto do projeto.

---

## 🔑 Acesso inicial

> Preencha com o usuário padrão do seu sistema, se houver.

| Usuário | Senha |
|---|---|
| `admin` | `admin` |

---

## 🎓 Contexto acadêmico

Projeto desenvolvido como **Projeto de Aplicação** do curso de **Sistemas de Informação** na **FHO Uniararas**, com o objetivo de praticar desenvolvimento desktop, CRUD, relacionamento entre tabelas e persistência de dados com SQLite.
