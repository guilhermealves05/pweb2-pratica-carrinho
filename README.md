# 🛒 InfoCom - E-commerce & Carrinho de Compras

Este projeto é uma aplicação web desenvolvida em React que simula o catálogo e o carrinho de compras de uma loja virtual. O foco principal da aplicação é a implementação de um **Estado Global** complexo utilizando as ferramentas nativas do React.

Desenvolvido como prática para a disciplina de Programação Web 2 do IFCE Campus Tauá.

## ✨ Funcionalidades Implementadas

* **Catálogo de Produtos:** Consumo de API (Fake Store API) para listagem de produtos com imagens, títulos e preços.
* **Busca:** Barra de pesquisa funcional para filtrar produtos pelo nome.
* **Detalhes do Produto:** Página dinâmica para exibir informações específicas de cada item.
* **Carrinho de Compras (Estado Global):**
  * Adição de itens a partir da página inicial ou da página de detalhes.
  * Atualização em tempo real do *badge* (bolinha vermelha) na barra de navegação.
  * Página dedicada do carrinho (`/cart`) listando itens, quantidades e subtotais.
  * Controle para incrementar (+), decrementar (-) e remover produtos.
  * Cálculo automático do valor total do pedido.
* **Persistência de Dados:** O estado do carrinho é salvo no localStorage do navegador, garantindo que o usuário não perca os itens escolhidos ao recarregar a página.

## 🛠️ Tecnologias Utilizadas

* **React (via Vite)** - Biblioteca JavaScript para construção da interface.
* **React Router DOM** - Gerenciamento das rotas e navegação da SPA (Single Page Application).
* **Context API & useReducer** - Padrão utilizado para o gerenciamento do estado global do carrinho, evitando o problema de *prop drilling*.
* **CSS** - Estilização responsiva e componentes modulares.
* **React Icons** - Ícones vetoriais padronizados.

## 🚀 Como executar o projeto localmente

Siga os passos abaixo para rodar o projeto na sua máquina:

1. Clone este repositório:
    git clone https://github.com/guilhermealves05/pweb2-pratica-carrinho.git

2. Acesse a pasta do projeto pelo terminal:
    cd pratica-react-03/infocom-base

3. Instale as dependências necessárias:
    npm install

4. Inicie o servidor de desenvolvimento:
    npm run dev

5. Abra o seu navegador no link indicado no terminal (geralmente http://localhost:5173/).

---

**Desenvolvido por:** Guilherme Alves dos Santos