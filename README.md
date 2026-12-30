# React coursework · Book explorer

A book browser built with TypeScript and Next.js. Search the Gutendex catalog, page through results, open a book and export selected records. Each branch captures a separate stage of the RS School React course.

**[Browse the App Router implementation](https://github.com/DmitriyRim/RS-React-2025/tree/nextjs-ssr-app-router-api)**

## Code tour

- [Book list](https://github.com/DmitriyRim/RS-React-2025/blob/nextjs-ssr-app-router-api/src/components/CardList/CardList.tsx) — server-side loading and pagination.
- [API layer](https://github.com/DmitriyRim/RS-React-2025/blob/nextjs-ssr-app-router-api/src/api/apiSlice.ts) — RTK Query endpoints for search and book details.
- [Component tests](https://github.com/DmitriyRim/RS-React-2025/tree/nextjs-ssr-app-router-api/src/tests/components) — Vitest and React Testing Library.
- [Forms exercise](https://github.com/DmitriyRim/RS-React-2025/tree/forms) — controlled and uncontrolled forms with React Hook Form and Yup.

## Run the book explorer

From the root of a fresh clone, with Node.js and npm installed, run

```sh
git switch nextjs-ssr-app-router-api
npm ci
npm run dev
```

Open the local URL printed by Next.js. Search requires access to [Gutendex](https://gutendex.com/). Run `npm test -- --run` for a single test pass.

## Other stages

[Class components](https://github.com/DmitriyRim/RS-React-2025/tree/class-components) · [Hooks and routing](https://github.com/DmitriyRim/RS-React-2025/tree/hooks-and-routing) · [State management](https://github.com/DmitriyRim/RS-React-2025/tree/app-state-management) · [Performance](https://github.com/DmitriyRim/RS-React-2025/tree/performance) · [React Router SSR](https://github.com/DmitriyRim/RS-React-2025/tree/react-router-ssr) · [Next.js Pages Router](https://github.com/DmitriyRim/RS-React-2025/tree/nextjs-ssr-pages-api)
