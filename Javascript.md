# Javascript

## Scientific string coercion performance comparison
I _(very carefully)_ measured that `'' + something` is 5% faster than `String(something)`. I still prefer latter for string coercion.

## Node: require cyclic dependencies
`require()` returns `{}` when requiring a cyclically dependent module. I'd rather have a warning.

## socket.io custom headers
```javascript
let socket = require("socket.io-client")("http://www.example.com", { extraHeaders: { Cookie: "foo=bar; baz=qux" }})
```

## Javascript remote debugging
There's a service for that: https://console.re/

## Simulating a HTTP redirect in JS
(source: https://stackoverflow.com/a/506004)
```javascript
window.location.replace("https://stackoverflow.com");
```

## Node: require JSON
Yes, you may require JSON.
```javascript
const data = require('./data.json');
```