# Assignment 2: Node.js and npm

## Node.js

**1. What is Node.js? Is it a language, a framework, or something else?**
Node.js is a runtime environment: a program that lets you run JavaScript outside the browser, for example on a server or in the terminal. It is not a language (the language is JavaScript) and not a framework (it does not impose a structure on your app).

**2. What is V8 and why does Node.js use it?**
V8 is the JavaScript engine made by Google for Chrome. It compiles JavaScript into machine code, which makes it very fast, so Node.js uses it to run JavaScript code and benefits every time V8 gets faster.

**3. What does "non-blocking I/O" mean? How can one Node.js process handle thousands of requests?**
Non-blocking I/O means that when Node.js starts a slow operation (reading a file, querying a database, a network call), it does not stop and wait: it moves on to other work and comes back when the result is ready. Because the single thread is never stuck waiting, one process can serve thousands of requests at the same time.

## Node.js and the browser

**4. Give two things you can use in the browser but not in Node.js, and two things you can use in Node.js but not in the browser.**
Browser only: the DOM (`document`, `window`) and `localStorage`. Node.js only: the `fs` module to read and write files on the computer, and the `process` object (environment variables, command-line arguments).

**5. Why can a Node.js developer use the newest JavaScript features, when a front-end developer often can't?**
A Node.js developer chooses which version of Node.js runs the app, so they can pick one that supports the new features. A front-end developer does not control which browser and version each visitor uses, so they must also support older browsers (or use tools that translate new code to old code).

## npm

**6. What does `npm install` do in a folder that has a `package.json`? Where do the packages go?**
It reads the dependencies listed in `package.json` and downloads all of them, together with the packages they depend on. They are put in the `node_modules/` folder of that project.

**7. What is the difference between `dependencies` and `devDependencies`? Which flag adds a package to each one?**
`dependencies` are packages the app needs in order to run (for example Express). `devDependencies` are packages needed only while developing (testing tools, linters, build tools). `npm install <package>` adds to `dependencies` (the `--save` flag is the default), and `npm install <package> --save-dev` (or `-D`) adds to `devDependencies`.

**8. What is an npm script? Write the `package.json` lines for a script called `dev` and the command to run it.**
An npm script is a named shortcut for a command, written in the `scripts` section of `package.json`, so you can run long commands with a short name.

```json
"scripts": {
  "dev": "node --watch src/server.js"
}
```

The command to run it is `npm run dev`.

**9. What does `^1.4.2` mean in `package.json`? And `~1.4.2`?**
`^1.4.2` accepts any newer version that should be compatible: minor and patch updates, so from 1.4.2 up to, but not including, 2.0.0. `~1.4.2` only accepts patch updates, so from 1.4.2 up to, but not including, 1.5.0.

**10. What is `package-lock.json` for? Should you commit it? Should you commit `node_modules/`?**
`package-lock.json` records the exact version of every installed package (including the packages of packages), so everyone who runs `npm install` gets the same result. Yes, commit it. No, do not commit `node_modules/`: it is huge and can be rebuilt with `npm install`, so it goes in `.gitignore`.

## CommonJS and ES Modules

**11. Write the same export and import in CommonJS and in ESM.**

CommonJS:

```js
// addTwo.js
function addTwo(num) {
  return num + 2;
}
module.exports = { addTwo };

// main.js
const { addTwo } = require("./addTwo.js");
```

ESM:

```js
// addTwo.js
export function addTwo(num) {
  return num + 2;
}

// main.js
import { addTwo } from "./addTwo.js";
```

**12. Give two ways to make Node.js treat a file as an ES module.**
Add `"type": "module"` to `package.json`, so all `.js` files of the project are ES modules. Or give the file the `.mjs` extension.

**13. Give two differences between CommonJS and ESM, apart from the syntax.**
First, CommonJS loads modules synchronously, while ESM loads them asynchronously, which is why only ESM allows top-level `await`. Second, `__dirname` and `__filename` exist in CommonJS but not in ESM, where you have to use `import.meta.url` instead.

**14. Which one should you use in a new project, and why?**
ESM. It is the official JavaScript standard, it works in both browsers and Node.js, and it supports features such as top-level `await` and tree shaking (removing unused code), so it is the better choice for the future.
