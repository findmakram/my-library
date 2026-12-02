# My Library

A small online bookstore built with React and React Router. Browse a catalogue of books, open a book's details, and manage a shopping cart with live totals.

**Live demo:** https://my-library-teal.vercel.app

![Screenshot of My Library](./My-Library.png)

## Features

- Home page with highlights, featured books and books on sale
- Book list sortable by price (low to high, high to low) and rating
- Book detail pages with a summary and recommended books
- Cart with quantity changes, item removal, and subtotal, tax (10%) and total
- Cart item count in the navigation bar
- Responsive layout

## Tech stack

React 18, React Router 6, Create React App (`react-scripts` 5), Font Awesome, plain CSS. Book data is a local array in `src/books.js`. Cart state lives in `App.js` and is not persisted.

## Getting started

Requires Node.js 18+.

```bash
git clone https://github.com/findmakram/my-library.git
cd my-library
npm install
npm start
```

## Scripts

| Script | Description |
| --- | --- |
| `npm start` | Start the dev server at http://localhost:3000 |
| `npm test` | Run tests in watch mode |
| `npm run build` | Production build in `build/` |

## Project structure

```
src/App.js          Routes and cart state
src/books.js        Book catalogue
src/pages/          Home, Books, BookInfo, Cart
src/components/     Nav, Landing, Highlights, Featured, Explore, Footer, Book
src/components/ui/  Price, Ratings, Highlight, BestBooks
```

Routes: `/`, `/books`, `/books/:id`, `/cart`.

## Author

Makram Ibrahim: [findmak.com](https://www.findmak.com) · [GitHub](https://github.com/findmakram) · [LinkedIn](https://www.linkedin.com/in/mak-ibrahim/)
