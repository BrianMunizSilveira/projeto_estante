# 📚 Minha Estante Virtual

> "Cada página lida é um passo em direção a um futuro mais consciente e inspirador."

Bem-vindo(a) ao **Minha Estante Virtual**! Este é um projeto frontend desenvolvido para catalogar, explorar e compartilhar minhas leituras de forma interativa. Funciona como um *Studio Split-View*: de um lado, a estante com a coleção de livros; do outro, um painel de leitura com sinopses, metadados e minhas resenhas críticas.

O projeto foi criado com o objetivo de aprimorar minhas habilidades em desenvolvimento web, ao mesmo tempo que serve como um refúgio literário digital e um portfólio vivo da minha jornada como leitor.

---

## 🚀 Tecnologias Utilizadas

O projeto foi construído utilizando tecnologias modernas de frontend, sem a necessidade de frameworks complexos (como React ou Vue), priorizando performance e simplicidade:

*   **HTML5** — Estrutura semântica e acessível.
*   **Tailwind CSS** (via CDN) — Estilização rápida, responsiva e com design system customizado (cores, tipografia e espaçamentos únicos).
*   **JavaScript (ES6+)** — Lógica de renderização, filtros de busca, manipulação de estado e interatividade (Vanilla JS).
*   **Google Fonts & Material Symbols** — Tipografia elegante (Inter e Merriweather) e ícones vetoriais.
*   **Arquitetura de Dados** — Todo o catálogo é gerenciado por um arquivo estático (`books.js`), facilitando a adição e manutenção de novos livros.

---

## 📂 Estrutura do Projeto

```text
/
├── index.html          # Estrutura principal da interface (UI)
├── app.js              # Lógica de renderização, filtros e interatividade
├── data
    └──books.js            # Banco de dados estático com todas as informações dos livros
├── README.md           # Documentação do projeto
└── src/
    └── img/
        └── capas/      # Diretório contendo as imagens das capas dos livros (.webp)
```

---

## ⚙️ Como Executar o Projeto

Como o projeto utiliza módulos JavaScript (`import/export`), é necessário rodá-lo através de um servidor local para evitar problemas de CORS.

1. Clone este repositório:
   ```bash
   git clone https://github.com/seu-usuario/minha-estante-virtual.git
   ```
2. Navegue até a pasta do projeto:
   ```bash
   cd minha-estante-virtual
   ```
3. Inicie um servidor local (você pode usar o Live Server do VS Code, Python ou Node.js):
   *   **Python:** `python -m http.server 8000`
   *   **Node.js (npx):** `npx serve`
4. Abra o navegador e acesse `http://localhost:8000`.

---

## 📖 Funcionalidades

*   **Catálogo Dinâmico:** Grade de livros gerada automaticamente a partir do arquivo `books.js`.
*   **Studio Split-View:** Layout responsivo que divide a tela entre a estante (esquerda) e os detalhes da obra selecionada (direita).
*   **Busca e Filtros:** Pesquisa por título, autor, editora, gênero ou tags. Filtros rápidos por categorias (Fantasia, Não-Ficção, Literatura Brasileira, Ficção, etc.).
*   **Abas de Conteúdo:** Alternância suave entre a aba de "Visão Geral & Sinopse" e a aba "Minha Resenha".
*   **Favoritos em Tempo Real:** Sistema em memória para favoritar e desfavoritar livros.
*   **Links Externos:** Acesso rápido às páginas do Skoob, Goodreads e site da Editora.

---

## 📝 Como Adicionar um Novo Livro

Para adicionar um novo livro à estante, basta inserir um novo objeto no array `booksData` dentro do arquivo `books.js`, seguindo o padrão:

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
    "time": "~ 5h 00m", // Formato: ~ Xh YYm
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
> **Dica:** Certifique-se de colocar a imagem da capa correspondente na pasta `src/img/capas/`.

---

## 👨‍💻 Autor

**Brian Muniz Silveira**
*   Apaixonado por literatura, tecnologia e pelo poder transformador da educação.
*   [LinkedIn](https://www.linkedin.com/in/brian-muniz-silveira/) | [GitHub](https://github.com/BrianMunizSilveira) | [Skoob](https://www.skoob.com.br/pt/user/67bd1f6b70c4abc337fc4158/bookshelf)

---

## 📄 Licença

Este projeto é de uso pessoal e educacional. Sinta-se à vontade para se inspirar na estrutura, mas lembre-se de que as resenhas e a curadoria são autorais. 😉
