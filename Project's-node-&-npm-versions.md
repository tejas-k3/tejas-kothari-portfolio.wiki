The current version of npm and node on top of which project is built is as below :
```
$ node -v
v16.15.0
$ npm -v
8.5.5
```

Running the project locally with version above these versions might cause unexpected failure.

For best results, do below steps :
1. nvm use 16.15.0
2. npm install (while being in same directory as package.json
3. npm start