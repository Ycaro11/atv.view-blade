# 💻 Projeto Blade & Routing (Laravel)

Este repositório contém a implementação prática de um sistema de rotas e visualizações utilizando o **Framework Laravel**. O foco do desenvolvimento foi o domínio do motor de templates **Blade** e a gestão de parâmetros dinâmicos via URL.

---

### 🛠️ Especificações Técnicas
A aplicação foi construída explorando os seguintes conceitos do ecossistema Laravel:
* **Engine Blade:** Uso de diretivas de controle (`@if`, `@foreach`), herança de layouts (`@extends`, `@section`) e inclusão de componentes (`@include`).
* **Routing System:** Implementação de rotas agrupadas, prefixadas e com tratamento de parâmetros obrigatórios e opcionais.
* **Padrão MVC:** Separação de responsabilidades entre as Views e o fluxo de dados gerenciado pelos Controllers.

---

### 🌐 Estrutura de Navegação

#### 🔹 Área Pública
Acessíveis diretamente pela raiz do projeto para navegação geral:
* ` / ` : Página Inicial com mensagem de boas-vindas.
* ` /sobrenos ` : Detalhes sobre a finalidade e objetivos deste projeto.
* ` /contato ` : Interface contendo formulário de interação.
* ` /login ` : Tela de autenticação e acesso ao sistema.

#### 🔹 Área Administrativa (Grupo de Rotas `/app`)
Seções internas que utilizam o prefixo de agrupamento obrigatório na URL:

| Rota | Descrição | Lógica Blade Aplicada |
| :--- | :--- | :--- |
| `/app/clientes` | Listagem dinâmica de usuários. | Validação de array de dados com `@foreach` ou `@forelse`. |
| `/app/fornecedores` | Gestão de parceiros via parâmetros. | Uso de `@if` para estilização condicional de status (cores). |
| `/app/produtos` | Catálogo flexível (Opcionais). | Exibição condicional baseada na presença de nome/preço. |

---

### 🧪 Casos de Teste (Exemplos de URL)

**1. Validação de Parâmetros Obrigatórios (Fornecedores):**
Para testar a lógica de cores e categorias, utilize o padrão:
> `http://localhost:8000/app/fornecedores/EmpresaX/ativo/nacional`

**2. Validação de Parâmetros Opcionais (Produtos):**
A visualização se adapta conforme os dados enviados:
* **Completo:** `/app/produtos/teclado/150.00` (Exibe nome e preço formatado).
* **Parcial:** `/app/produtos/mouse` (Exibe apenas o nome do item).
* **Vazio:** `/app/produtos` (Exibe a mensagem padrão do catálogo).

---
**Desenvolvido como atividade prática de desenvolvimento Web.**