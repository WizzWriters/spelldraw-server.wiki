# Developing tips with VS Code and Docker

## Dev Containers extension

When using docker the exact node environment used in our project is installed only inside the container. That's why the easiest way to get working IntelliSense and autocompletion is by using the VS Code [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension.

## Steps to get the developing environment running

* Install the [Dev Containers](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers) extension.
* Make sure the containers are up.
* Connect to the container.

![image](https://github.com/WizzWriters/spelldraw-server/assets/58264216/31590a54-09d9-4414-b4e5-b7ee2b1ab04c)

![image](https://github.com/WizzWriters/spelldraw-server/assets/58264216/ffd2d5fa-0f1a-4d64-bb7b-4e13055583e7)

* Install all relavent extensions inside the container (Prettier, ESLint etc.).

![image](https://github.com/WizzWriters/spelldraw-server/assets/58264216/aa8b341b-613c-4e25-b09e-d7e19ffac06f)

![image](https://github.com/WizzWriters/spelldraw-server/assets/58264216/48f792e5-7720-40ee-9bea-67c0d721114c)

* Open /app folder.

![image](https://github.com/WizzWriters/spelldraw-server/assets/58264216/ca9f180b-df58-4d9a-810b-5c2b61bc0e09)

* You are good to go!

## Source code modification

`/app` folder is bounded to the host folder with source code, so any modification inside container will be reflected in host as well. Server watches for any source code modifications and reloads automatically. 

**Note for Windows users:** It is highly recommended to use WSL2. Otherwise when using Windows You need to uncomment the watchOptions in tsconfig.json:

```
  "watchOptions": {
    "watchFile": "dynamicPriorityPolling",
    "watchDirectory": "dynamicPriorityPolling"
  }
```

That's because native fs events will not transfer to the container when using windows file system and it won't be able to detect changes made to files.
