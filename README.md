
# Fundamentos do HTML

Bem-vindo(a) ao repositório **FundamentosHTML**\! Este projeto foi criado com o objetivo de servir como um guia prático e um recurso de estudo para qualquer pessoa que queira aprender ou aprofundar seus conhecimentos em HTML (HyperText Markup Language), a linguagem de marcação que estrutura todo o conteúdo da web.

O projeto foi desenvolvido inteiramente com HTML, focando em explicar o propósito de cada tag e a importância da semântica para a construção de páginas web acessíveis, organizadas e otimizadas.

## 🎯 Objetivo do Projeto

A ideia principal é desmistificar o HTML, mostrando que, além de "colocar coisas na tela", ele tem um papel fundamental em dar significado e estrutura ao conteúdo. Navegue pelos arquivos para ver exemplos práticos de como cada elemento é utilizado.

Este repositório é um espaço para:

  * **Aprender:** Entender o que cada tag HTML faz.
  * **Consultar:** Usar como um guia de referência rápida.
  * **Praticar:** Baixar os arquivos e fazer seus próprios experimentos.

## 📂 Estrutura do Repositório

Cada arquivo `.html` neste projeto aborda um grupo específico de tags ou um conceito importante. A estrutura foi pensada para facilitar o aprendizado progressivo.

*(Você pode adicionar aqui uma breve descrição dos arquivos, por exemplo:)*

  * `01-estrutura-basica.html`: Mostra o esqueleto de toda página HTML.
  * `02-tags-de-texto.html`: Foca em tags de formatação de texto como parágrafos, títulos e ênfase.
  * `03-listas-e-links.html`: Explica como criar listas ordenadas, não ordenadas e links de navegação.
  * `04-semantica.html`: Demonstra o uso de tags semânticas para estruturar o layout da página.
  * `05-tabelas-e-formularios.html`: Cobre o uso de tabelas para dados e a criação de formulários interativos.

## 🤔 O que é HTML e por que a Semântica é Importante?

HTML não é uma linguagem de programação, mas sim uma **linguagem de marcação**. Ela utiliza *tags* para "marcar" e descrever as diferentes partes de um documento, como títulos, parágrafos, imagens e links.

### O que são Tags?

Tags são os blocos de construção de uma página HTML. Elas geralmente vêm em pares: uma tag de abertura (ex: `<p>`) e uma tag de fechamento (ex: `</p>`). O conteúdo fica entre elas.

**Exemplo:**

```html
<p>Isso é um parágrafo.</p>
```

### O Poder da Semântica

No início da web, tags como `<div>` e `<span>` eram usadas para quase tudo, muitas vezes com classes para descrever seu propósito (ex: `<div class="header">`). O HTML5 introduziu **tags semânticas**, que carregam um significado intrínseco.

Usar a tag correta para o conteúdo correto traz enormes vantagens:

  * **Acessibilidade:** Leitores de tela para pessoas com deficiência visual utilizam a semântica para navegar e interpretar o conteúdo da página de forma lógica. Uma tag `<nav>` indica claramente que ali está o menu de navegação.
  * **SEO (Search Engine Optimization):** Motores de busca como o Google entendem melhor a estrutura do seu site, o que ajuda a ranquear seu conteúdo de forma mais eficiente. Um `<h1>` tem mais peso para o Google do que um simples parágrafo em negrito.
  * **Manutenção do Código:** Um código semântico é mais fácil de ler, entender e dar manutenção, tanto para você quanto para outros desenvolvedores.

## 📜 Exemplos de Tags Comuns e Semânticas

Aqui estão algumas das tags que você encontrará neste projeto:

### Tags Estruturais Básicas

  * `<html>`: O elemento raiz de toda a página.
  * `<head>`: Contém metadados sobre o documento (título, links para CSS, etc.).
  * `<body>`: Contém todo o conteúdo visível da página.

### Tags de Texto

  * `<h1>`, `<h2>`, ... `<h6>`: Títulos e subtítulos, sendo `<h1>` o mais importante.
  * `<p>`: Parágrafo.
  * `<a>`: Link (âncora).
  * `<strong>`: Indica uma forte importância (geralmente exibido em negrito).
  * `<em>`: Indica ênfase (geralmente exibido em itálico).

### Tags Semânticas de Layout

  * `<header>`: Cabeçalho da página ou de uma seção. Geralmente contém o logo, título principal e navegação.
  * `<nav>`: Bloco de navegação principal (menu).
  * `<main>`: Define o conteúdo principal e único da página.
  * `<article>`: Representa um conteúdo independente e completo, como um post de blog ou uma notícia.
  * `<section>`: Agrupa conteúdos relacionados tematicamente.
  * `<aside>`: Conteúdo secundário, como uma barra lateral (sidebar).
  * `<footer>`: Rodapé da página ou de uma seção, contendo informações de autor, copyright, etc.

**Exemplo de estrutura semântica:**

```html
<body>
    <header>
        <h1>Meu Blog de HTML</h1>
        <nav>
            <ul>
                <li><a href="#">Início</a></li>
                <li><a href="#">Sobre</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <article>
            <h2>O que é HTML Semântico?</h2>
            <p>Neste artigo, vamos explorar...</p>
        </article>
    </main>

    <footer>
        <p>&copy; 2025 FundamentosHTML. Todos os direitos reservados.</p>
    </footer>
</body>
```

## 🚀 Como Usar este Repositório

1.  **Clone o repositório:**
    ```bash
    git clone https://github.com/rsvdrigo/FundamentosHTML.git
    ```
2.  **Navegue pelos arquivos:** Abra os arquivos `.html` em seu navegador para ver o resultado renderizado.
3.  **Estude o código:** Abra os mesmos arquivos em um editor de código (como o VS Code) para ler os comentários e entender como as tags foram utilizadas.
4.  **Experimente:** Modifique o código, crie novas páginas e teste o comportamento de cada tag\!

## 🤝 Como Contribuir

Este é um projeto de estudo, mas sugestões são sempre bem-vindas\! Se você encontrar um erro, tiver uma ideia para um novo exemplo ou quiser melhorar uma explicação, sinta-se à vontade para abrir uma **Issue** ou enviar um **Pull Request**.

-----

Feito com ❤️ para a comunidade de desenvolvedores. Espero que ajude na sua jornada\!
