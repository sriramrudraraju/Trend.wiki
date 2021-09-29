* yarn [workspaces](https://classic.yarnpkg.com/lang/en/docs/workspaces/)
* Create package.json in root folder. Add the config
```
{
  "name": "trend",
  "private": true,
  "workspaces": [
    "client",
    "server"
  ],
  "scripts": {
    "client": "yarn workspace client start",
    "server": "yarn workspace server start"
  }
}
```
* `yarn add concurrently` to install `concurrently` which helps running scripts concurrently.
* Add `start` script to package.json scripts
```diff
+ "start": "concurrently --kill-others-on-fail \"yarn server\"  \"yarn client\""
```
* Delete `node_modules` from client and server folders and in root folder, run `yarn install` to install all dependencies in the workspace.