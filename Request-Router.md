## About
SourceBin uses a custom written request router. The aim of the router was to be easy to use and familiar to people. In design it is similar to [Express](https://www.npmjs.com/package/express), but more simplistic.

## Usage
Using the router should be fairly easy. It is middleware based, which means it takes a set of callbacks that will be executed in order. For example:
```js
router.get('/', (res, data, next) => {
  console.log('Got a request on path "/"');
  next();
}, (res, data, next) => res.html(200, '<h1>Hello World</h1>'));
```
Here we listen for a `get` request on the path `/`. When a request comes in the first callback is executed, which logs `Got a request on path "/"` into console. That callback gets a `next` method which can be called to pass execution onto the next callback. The next callback ends the request by sending back html with a statuscode of `200`.

## Methods
Information about methods can be found in the [source-code](https://github.com/SebastiaanYN/SourceBin/tree/master/utils/Router) of the router.