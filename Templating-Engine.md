## About
In the start SourceBin used a simple converter to render html pages before sending it to the client. The converter wasn't a good way of handling the task of rendering homepages and it had many flaws. To replace the converter a templating engine was written. The engine is in design similar to [EJS](https://www.npmjs.com/package/ejs).

## Usage
Using the engine is very easy. The engine has 2 methods, `render` and `compile`. Compile turns a provided template into executable code, render compiles and then executes the code. For example:
```js
const engine = new Engine();
engine.render('<p>Welcome to <%= name %>!</p>', { name: 'SourceBin' }); // <p>Welcome to SourceBin!</p>
```

## Methods
Information about methods can be found in the [source-code](https://github.com/SebastiaanYN/SourceBin/blob/master/utils/Engine.js) of the engine.