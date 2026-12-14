# CCS06 Module 1 — Student Profile

A beginner web development exercise for CCS06. The project demonstrates basic HTML structure, CSS layout and responsive styling, JavaScript functions and DOM events, and introductory TypeScript types and interfaces.

## Project files

| File | Purpose |
| --- | --- |
| `index.html` | Main webpage structure |
| `style.css` | Page styling and responsive layout |
| `app.js` | Handles the name input and greeting interaction in the browser |
| `basics.ts` | Demonstrates TypeScript variables, types, functions, and interfaces |
| `profile.ts` | TypeScript version of the greeting interaction |
| `package.json` | Project metadata and TypeScript build command |
| `.gitignore` | Keeps installed dependencies and local files out of Git |

## Run the webpage

1. Download or clone this repository.
2. Open `index.html` in a web browser.
3. Enter a name in the input field.
4. Select **Greet me** to display the greeting.

No framework or development server is required for the basic webpage.

## TypeScript

Install the development dependency with:

```bash
npm install
```

Then check the TypeScript files with:

```bash
npm run build
```

The browser currently loads `app.js`. The TypeScript files are included as learning exercises and are not loaded directly by the webpage.

## Notes

This is an introductory coursework project. The source files are kept at the repository root so they can be viewed individually on GitHub. The `node_modules` folder is intentionally excluded; dependencies can be restored using `npm install`.
