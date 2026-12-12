<div align="center">

# 📚 Minha Estante Virtual

> "Cada página lida é um passo em direção a um futuro mais consciente e inspirador."

Catálogo interativo das minhas leituras: **40 obras** e **38 resenhas** em um *Studio Split-View* — de um lado a estante, do outro a ficha completa de cada livro.

[![Demo](https://img.shields.io/badge/Demo-Acessar%20o%20site-8B5E3C?style=for-the-badge&logo=vercel&logoColor=white)](https://projeto-estante.vercel.app/)

<a href="https://projeto-estante.vercel.app/"><img src="assets/screenshot.jpg" alt="Screenshot da Minha Estante Virtual" width="880"></a>

</div>

---

## Sobre o projeto

A **Minha Estante Virtual** é um projeto front-end para catalogar, explorar e compartilhar minhas leituras. Ao selecionar um livro na estante, um painel de leitura exibe sinopse, metadados (editora, ano, páginas, gênero), minha avaliação e minha resenha — sem recarregar a página.

O projeto nasceu para aprimorar minhas habilidades em desenvolvimento web e, ao mesmo tempo, servir como um refúgio literário digital: um portfólio vivo da minha jornada como leitor.

---

## Funcionalidades

- **Catálogo dinâmico** — grade de livros gerada automaticamente a partir dos dados em `data/books.js`
- **Studio Split-View** — layout que divide a tela entre a estante e os detalhes da obra selecionada
- **Busca e filtros** — pesquisa por título, autor ou gênero, com filtros rápidos por categoria
- **Abas de conteúdo** — alternância entre "Visão Geral & Sinopse" e "Minha Resenha"
- **Favoritos** — sistema em memória para favoritar e desfavoritar livros durante a navegação
- **Status de leitura** — selos de *Lido*, *Favorito* e *Lendo* em cada obra
- **Links externos** — acesso rápido às páginas do Skoob, Goodreads e da editora

---

## Tecnologias

Construído sem frameworks, priorizando performance e simplicidade:

- **HTML5** — estrutura semântica e acessível
- **Tailwind CSS** (via CDN) — estilização responsiva com design system customizado
- **JavaScript (ES6+)** — renderização, filtros, busca e manipulação de estado em Vanilla JS, com módulos `import/export`
- **Google Fonts e Material Symbols** — tipografia Inter e Merriweather, e ícones vetoriais
- **Dados estáticos** — todo o catálogo vive em `data/books.js`, o que facilita adicionar e manter novos livros

---

## Estrutura do projeto

```text
projeto_estante/
├── index.html          # Estrutura principal da interface
├── app.js              # Renderização, filtros, busca e interatividade
├── data/
│   └── books.js        # Catálogo com as informações de todos os livros
├── assets/
│   └── screenshot.jpg  # Imagem de apresentação deste README
├── src/
│   └── img/
│       └── capas/      # Capas dos livros (.webp)
└── readme.md           # Documentação do projeto
```

---

## Como executar

Como o projeto usa módulos JavaScript (`import/export`), é necessário rodá-lo por um servidor local para evitar problemas de CORS.

1. Clone o repositório:

   ```bash
   git clone https://github.com/BrianMunizSilveira/projeto_estante.git
   cd projeto_estante
   ```

2. Inicie um servidor local:

   ```bash
   # Python
   python -m http.server 8000

   # ou Node.js
   npx serve
   ```

3. Abra `http://localhost:8000` no navegador.

---

## Como adicionar um novo livro

Insira um novo objeto no array `booksData`, em `data/books.js`, seguindo o padrão abaixo, e coloque a capa correspondente em `src/img/capas/`:

```javascript
{
    "id": "identificador-unico",
    "title": "Título do Livro",
    "author": "Nome do Autor",
    "publisher": "Editora",
    "collection": "Editora • Coleção",
    "year": 2024,
    "pages": 300,
    "genre": "Gênero",
    "time": "~ 5h 00m",
    "rating": 5,
    "status": "favorito", // ou "lido", "lendo"
    "coverUrl": "./src/img/capas/nome-da-capa.webp",
    "quote": "Uma citação marcante (opcional).",
    "quoteAuthor": "- Autor da citação",
    "synopsis1": "Primeiro parágrafo da sinopse.",
    "synopsis2": "Segundo parágrafo da sinopse.",
    "review": "Sua resenha aqui...\n\nUse \\n\\n para separar parágrafos.",
    "tags": ["Tag1", "Tag2"],
    "links": {
        "skoob": "https://...",
        "goodreads": "https://...",
        "publisher": "https://..."
    }
}
```

---

## Atividade do repositório

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/BrianMunizSilveira/BrianMunizSilveira/main/glancecard/projeto_estante-dark.svg">
  <img src="https://raw.githubusercontent.com/BrianMunizSilveira/BrianMunizSilveira/main/glancecard/projeto_estante-light.svg" width="880" alt="Atividade do repositório projeto_estante">
</picture><br>
<sub>Feito com <a href="https://github.com/gfazioli/glancecard">glancecard</a> · atualizado diariamente</sub>

</div>

---

## Autor

**Brian Muniz Silveira** — desenvolvedor front-end, apaixonado por literatura, tecnologia e pelo poder transformador da educação.

[GitHub](https://github.com/BrianMunizSilveira) · [LinkedIn](https://www.linkedin.com/in/brian-muniz-silveira-220367297/) · [Portfólio](https://portfolio-brianmuniz.vercel.app/) · [Skoob](https://www.skoob.com.br/pt/user/67bd1f6b70c4abc337fc4158/bookshelf)

---

## Licença

Projeto de uso pessoal e educacional. Sinta-se à vontade para se inspirar na estrutura, mas as resenhas e a curadoria são autorais.
