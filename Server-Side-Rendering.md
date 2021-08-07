Sling.js is capable of Server Side Rendering.

The ```renderToString``` function is used to generate HTML from components. Then, the front-end application can use the same component definition in conjunction with the ```hydrate``` function to hydrate the HTML received from the server. By using the ```hydrate``` function, Sling.js will update the component according to subsequent changes to state. The ```slTrustChildren``` structural directive is of particular use for Sling.js SSR. See [Directives](https://github.com/puckowski/Sling.js/wiki/Directives).

The following is a basic example of rendering a component to HTML using Node.js:

```javascript
import http from 'http';

import { textNode, markup, renderToString } from 'slingjs/sling.min.es5';

class TestComponent1 {
  view() {
    return markup('div', {
      attrs: {
        style: 'color: blue;',
        id: 'testdiv'
      }, 
      children: [
        markup('span', {
          children: [
            textNode('Plain text')
          ]
        }),
        textNode('DOMString')
      ]
    })
  }
}

const server = http.createServer((req, res) => {
  res.writeHead(200, {'Content-Type': 'text/plain'});
  res.end(renderToString(new TestComponent1()));
}).listen(1337, '127.0.0.1');

console.log('Server running at http://127.0.0.1:1337/');

export default server;
```

For a complete example of sending components as HTML, see the project at [Sling.js SSR Example](https://github.com/puckowski/slingjs-ssr-example)