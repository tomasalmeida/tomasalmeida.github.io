---
title: "Simular un servidor http post con node.js"
date: 2021-01-06T21:55:47+01:00
draft: false
tags: ["node.js", "tricks", "server"]
categories: ["test"]
ShowToc: true
TocOpen: false
weight: 2
---

_Este artículo fue traducido con IA y no ha sido revisado._

A veces necesitamos contactar con servidores remotos y enviarles datos. Es difícil probar toda la funcionalidad si el servidor remoto no ofrece un entorno sandbox.

Una forma fácil de hacerlo es crear un servidor http mock y, para mí, la manera más sencilla de hacerlo es con node.js

## Instalar node.js

Node.js ofrece una estupenda [página de descargas](https://nodejs.org/en/download/); yo prefiero usar las [opciones de gestor de paquetes](https://nodejs.org/en/download/package-manager/). En macOS uso brew:

```shell
brew install node
```

## Crea tu servidor de pega

Crea un fichero `server.js` y escribe:

```javascript
var http = require('http');

// obtiene el puerto de los argumentos o usa 8000 por defecto
var port = process.argv[2] || 8000

var server = http.createServer(function (request, response) {
    
    const { headers, method, url } = request;
    
    console.log('--- HEADERS ---');
    console.log(headers);
    console.log('--------------');
    console.log('Method: ' + method);
    console.log('URL: ' + url);
    console.log('--------------');
    
    // imprime los datos de la petición
    request.on('data', (chunk) => {
        console.log('---- BODY ----');
        console.log(chunk.toString());
        console.log('--------------');
    });

    // estado de la respuesta y content-type
    response.statusCode = 200;
    response.setHeader('Content-Type', 'text/plain; charset=utf-8');
    response.setHeader('X-Custom-Header', 'Yes, we have');
    
    // contenido de la respuesta
    response.write('Thanks ');
    response.end('for the message.\n');
    
});

server.listen(port);

console.log('Server running on port ' + port);
```

Después, simplemente ejecútalo:

```shell
node server.js 9999
```

Algunas explicaciones sobre este pequeño script:
1. El servidor escucha cualquier petición (POST, GET, etc..)
2. Este servidor imprime las cabeceras, el método usado y la url y, en otro punto, el body.
3. La respuesta es un HTTP 200 (OK), 2 cabeceras y algo de contenido. 

Puedes mejorarlo y meter lógica en la respuesta.

Si encuentras algún error o quieres ayudarme a mejorar este artículo, por favor [comenta en la pull request](https://github.com/tomasalmeida/tomasalmeida.github.io/pull/2)

## Referencia:
* https://nodejs.org/es/docs/guides/anatomy-of-an-http-transaction
