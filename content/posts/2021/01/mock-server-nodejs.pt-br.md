---
title: "Simulando um servidor http post com node.js"
date: 2021-01-06T21:55:47+01:00
draft: false
tags: ["node.js", "tricks", "server"]
categories: ["test"]
ShowToc: true
TocOpen: false
weight: 2
---

_Este artigo foi traduzido por IA e não foi revisado._

Às vezes precisamos entrar em contato com servidores remotos e enviar dados para eles. É difícil testar a funcionalidade inteira se o servidor remoto não oferece um ambiente de sandbox.

Uma forma fácil de fazer isso é criar um servidor http mock e, para mim, a maneira mais fácil de fazer isso é com node.js

## Instale o node.js

O Node.js tem uma ótima [página de download](https://nodejs.org/en/download/); eu prefiro usar as [opções de gerenciador de pacotes](https://nodejs.org/en/download/package-manager/). No macOS, uso o brew:

```shell
brew install node
```

## Crie o seu servidor de mentirinha

Crie um arquivo `server.js` e escreva:

```javascript
var http = require('http');

// pega a porta dos argumentos ou usa 8000 por padrão
var port = process.argv[2] || 8000

var server = http.createServer(function (request, response) {
    
    const { headers, method, url } = request;
    
    console.log('--- HEADERS ---');
    console.log(headers);
    console.log('--------------');
    console.log('Method: ' + method);
    console.log('URL: ' + url);
    console.log('--------------');
    
    // imprime os dados da requisição
    request.on('data', (chunk) => {
        console.log('---- BODY ----');
        console.log(chunk.toString());
        console.log('--------------');
    });

    // status da resposta e content-type
    response.statusCode = 200;
    response.setHeader('Content-Type', 'text/plain; charset=utf-8');
    response.setHeader('X-Custom-Header', 'Yes, we have');
    
    // conteúdo da resposta
    response.write('Thanks ');
    response.end('for the message.\n');
    
});

server.listen(port);

console.log('Server running on port ' + port);
```

Depois, é só rodar:

```shell
node server.js 9999
```

Algumas explicações sobre esse pequeno script:
1. O servidor escuta qualquer requisição (POST, GET, etc..)
2. Esse servidor imprime os headers, o método usado e a url e, em outro ponto, o body.
3. A resposta é um HTTP 200 (OK), 2 headers e algum conteúdo. 

Você pode melhorá-lo e colocar lógica na resposta.

Se você encontrou algum erro ou quer me ajudar a melhorar este artigo, por favor [comente no pull request](https://github.com/tomasalmeida/tomasalmeida.github.io/pull/2)

## Referência:
* https://nodejs.org/es/docs/guides/anatomy-of-an-http-transaction
