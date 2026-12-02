# React Sem 3

A single Vite + React app. Each lecture's components live in their own `Lec-0N` folder and are wired up in `src/App.jsx` (earlier lectures are left commented out, so uncomment the one you want to view).

## Lecture guide

| Folder | Topic | Files |
|---|---|---|
| Lec-01 | Intro / setup | (empty placeholder) |
| Lec-02 | `useState` + `useEffect` | `useEffectDemo.jsx` |
| Lec-03 | React Router, `useParams`, `useNavigate` | `Navbar`, `Home`, `About`, `ProductList`, `ProductData` (product detail by id) |
| Lec-04 | Context API (`createContext`, `useContext`) | `Context.jsx`, `A.jsx` |
| Lec-05 | `useReducer` | `useReducerDemo.jsx`, `ToDoList.jsx` |
| Lec-06 | Performance: `useMemo`, `useCallback`, child re-renders | `MemoFuncDemo.jsx`, `Child.jsx` |
| Lec-07 | Search with `useEffect` + `useMemo` | `ProductSearch.jsx` |

## Project layout

- `src/` — app entry (`main.jsx`, `App.jsx`, styles, assets)
- `public/` — static assets
- `dist/` — production build output
- `vite.config.js`, `eslint.config.js` — tooling

## Run

```bash
npm install
npm run dev      # dev server
npm run build    # production build into dist/
```
