## Server Generator
* In Root folder run `npx express-generator server` to create a template of express.js. [express generator](https://expressjs.com/en/starter/generator.html)
* In Server dir run `yarn install` & `yarn start` to start server at `http://localhost:3000/`
* Delete /views since we dont need it.
>Note: since we ignoring the views, change res.render to res.send("Hello World")
* Create a `.gitignore` file and add the below to it
```
# dependencies
/node_modules
```

## Converting to typescript
* `yarn add -D typescript @types/cookie-parser @types/http-errors @types/morgan @types/node @types/debug ts-node` Installs necessary dependencies in types for express.
* Create a `src` folder and move `/routes` and `app.js` into it.
* `npx tsc --init` to create tsconfig file.
  * Look the tsconfig file in this repo change the necessary ones.
```
"rootDir": "./",
"sourceMap": true,
"outDir": "dist"
```
* Rename all the extensions in /src from .js to .ts.
* Once renamed, change all imports from require to import syntax.
* Remove unnecessary code from `app.ts` since we dont need views related logic. Add necessary types.
* Typescript complies the code to `dist` folder. So,`app.js` is repositioned, in bin/www file change
* Create a file `index.ts` in `./server` root and copy code from `./bin/www` and paste it in index.ts and translate to typescript syntax.
  * change the port to `8000`
* Change package.json start script.
```diff
- "start": "node ./bin/www"
+ "start": "tsc && node ./dist/index.js"
```
* Add `cors` library for cross-origin issues from client


