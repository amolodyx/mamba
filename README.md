# DALAS landing (React)

Лендос DALAS на **Vite + React + TypeScript + TailwindCSS** (Tailwind v4 через `@tailwindcss/vite`).

## Запуск

```bash
cd molodykh/dalas-landing-react
npm install
npm run dev
```

## React Bits

React Bits даёт компоненты/анимации для React. Подход из их доки:

- открыть компонент → вкладка Code
- поставить зависимости (`npm install ...`)
- скопировать код и использовать в проекте

Ссылки:
- [React Bits — Introduction](https://reactbits.dev/get-started/introduction)
- [React Bits — Installation](https://reactbits.dev/get-started/installation)

## React Bits MCP (Cursor)

React Bits рекомендуют подключить **shadcn MCP server**, чтобы искать/добавлять компоненты из React Bits через “обычные” запросы в чате.

Мы уже добавили registry React Bits в `components.json`. Дальше выполни в этом проекте:

```bash
cd molodykh/dalas-landing-react
npx shadcn@latest mcp init --client cursor
```

После этого **перезапусти Cursor**.

Источник: https://reactbits.dev/get-started/mcp

