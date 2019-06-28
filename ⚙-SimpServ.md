#🛠 Bulding a 50 lines of code node web server

SimpServ simple Server is a, small footprint, node js, web Server, in a single page of javascript, which is exciting.

It's purpose is to provide a 💨quick and 💩dirty local dev server for js, html and css.

For this 📃recipe we will require some node packages from the basic nodejs library.

```javascript
const http = require('http')
const url = require('url')
const fs = require('fs')
```

The 🚂'engine' is started when ___start()___ is called via the command line using node or npm.

#####📄For example:

  ```node simpserv.js```, or (if you have the package.json) ```npm run serv```

The start function is quite simple. A server (```http.createServer().listen()```) is created and told to listen to the browser.

The ```onRequest()``` function is injected into createServer with the request.on event handler, which waits eagerly to receive input (ie: a uri).

```javascript
function start () {
  http.createServer(onRequest).listen(config.port)
  console.log('SimpServ running')
  function onRequest(request, response) {
    request.on('error', function(err){ console.log('err ', err) })
    router(request, response)
  }
}
```

Every time the ___request.on___ event recieves a new uri it passes it to the router function.

The router function handles everthing else. In a larger project this might be included as a module, anyway, here it is ...

```javascript
const router = (request, response) => {
  let filename = url.parse(request.url).pathname
  filename = filename.replace('/', '')
  if (filename == '') filename = config.index
  let path = (config.root == '' ? filename : `${config.root}/${filename}`)
  let bits = path.split('.')
  let ext = bits[bits.length - 1]
  let ct = 'text/html;'
  if (ext == 'css') ct = 'text/css;'
  if (ext == 'js') ct = 'text/javascript;'

  fs.readFile(path,  (err, page) => {
    if (err) console.log(err)
    response.writeHead(200, { 'Content-Type': `${ct}charset=utf-8` })
    if (page) {
      response.write(page)
    } else {
      response.write('Error')
    }
    response.end()
  })
}
```

In the first few lines we extract path from root uri,

ie: root = / or '', anything after the ___/___ is considered to be path.

eg: <br>https://localhost/myproject/ = / or ''
<br>https://localhost/myproject/index.html = index.html
<br>https://localhost/myproject/some/place = some/place

We use index.html as the default file if the path is empty.

Next we inspect the path for extensions in this case only css and js, but other extensions can be added here (eg: php). The desired MIME type is selected into ___ct___

Finally readfile is called, passing in the path, and if it finds the referenced file (which should be in, _or relative_, to the root or _node running_ folder)
