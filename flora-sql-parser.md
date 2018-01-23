Saibaba Vinayakaya Namaha! Saraswati devi

### Objective

We use `flora-sql-parser` in our project. 

But, it does not have any documentation to it, which is very sad.

So we want to build our own docs. :)

Lets get started.

### About 

This page discusses flora-sql-parser and how it is built. 

We shall progressively add usage docs. By observing the various use cases.

This is important as we shall know what queries we make, why we make them and that enables us to switch our tools if we want to, in the future.

### Init

```sh
$ mkdir Code-SqlAST
$ cd Code-SqlAST
$ npm init -y
```

### Install

```sh
npm install flora-sql-parser --save
```

### Use

Let's just use the base example from the project's page.


```js
const Parser = require("flora-sql-parser").Parser;
const parser = new Parser();
const ast = parser.parse("SELECT * FROM t");

console.log(ast);

```

### Run

```sh
$ node index.js
{ type: 'select',
  options: null,
  distinct: null,
  columns: '*',
  from: [ { db: null, table: 't', as: null } ],
  where: null,
  groupby: null,
  having: null,
  orderby: null,
  limit: null }
```

### Understanding

* We have required `flora-sql-parser`.
* We are interested in the `Parser`.
* `Parser` is a constructor function/class.
* We instantiate the Parser.
* We have a `parse` method on the parser's instance.
* We can pass it a `SQL command` as a string.
* We get an object back, which represents the `AST`.

Awesome!

Let's step back and log the `Parser` and it's instance methods.


```js
const Parser = require("flora-sql-parser").Parser;
const parser = new Parser();
const ast = parser.parse("SELECT * FROM t");

console.log('The Parser', Parser);
console.log('Parser instance', parser);

```

```sh
$ node index.js
The Parser class Parser {
    parse(sql) {
        return parseFn(sql);
    }
}
Parser instance Parser {}
```

Okay! That is interesting.  

We now understand that the `Parser` is a simple class.

It has one method. `parse`.

The parse method takes in `sql` and it returns the output of a `parseFn(sql)`.

Cool.

### flora-sql-parser in depth

At this point of time, it makes sense to go ahead and observe the contents of the [flora-sql-parser](https://github.com/godmodelabs/flora-sql-parser) project and see what's inside and how it is written.

After digging around inside the project, i have quickly made notes, so that anyone can follow trail.


#### Background

* The organization that is responsible for this project is (https://github.com/godmodelabs)
* The project is a part of an ecosystem. 
* [flora](https://github.com/godmodelabs/flora) is the root and acronyms for FLexible Open Rest Api. It is a tool to quickly build REST apis. The other projects support the root project.
* Thus there are other projects such as flora, flora-sql-parser, flora-elasticsearch, flora-mongodb, flora-auth-jwt, flora-ql, flora-ql-compile, flora-csv, flora-cluster, flora-errors etc.

#### Internals

* Firstly we can quickly observe the [package.json](https://github.com/godmodelabs/flora-sql-parser/blob/master/package.json) to understand the flora-sql-parser library's dependencies and build process.

###### Dependencies

* There are 3 major dependencies. 

```json
  "dependencies": {
    "flora-errors": "^0.7.0",
    "has": "^1.0.1",
    "pegjs": "^0.10.0"
  },
```

###### Scripts

```json
  "scripts": {
    "install": "./node_modules/.bin/pegjs -o pegjs-parser.js sql.pegjs",
    "test": "./node_modules/.bin/grunt test",
    "lint": "grunt lint"
  },
```

There are three tasks associated with this project. 

* A `lint` task
* A `test` task
* An `install` task

### What is pegjs?

* [pegjs](https://pegjs.org/) is a parser generator library.

> Given a grammar file, pegjs generates a parser.

There are multiple ways we can use `pegjs`.

* We can install it as a dependency using npm and require it our code.

```js
var peg = require("pegjs");
var parser = peg.generate("start = ('a' / 'b')+");
```

* We can run it at the command line.

```sh
$ pegjs -o arithmetics-parser.js arithmetics.pegjs
```

Now back to our tool,

The install task for flora-sql-parser uses the second approach.

It runs the binary file `./node_modules/.bin/pegjs` with some arguments.

```sh
./node_modules/.bin/pegjs -o pegjs-parser.js sql.pegjs
```


### The sql.pegjs file

* https://github.com/godmodelabs/flora-sql-parser/blob/master/sql.pegjs is the grammar file that is used to generate the parser.

* This parser is based off Alibaba's [nquery](https://github.com/alibaba/nquery) and is an extract from it's grammar https://github.com/alibaba/nquery/tree/master/peg

* Given this grammar file, `pegjs` generates a parser.


### The codebase


The project has the following files.

* [index.js](https://github.com/godmodelabs/flora-sql-parser/blob/master/index.js)

The index file just exports the parser and utilities.

```js
'use strict';

const Parser = require('./lib/parser');
const util = require('./lib/util');

module.exports = { Parser, util };

```

* [lib/parser.js](https://github.com/godmodelabs/flora-sql-parser/blob/master/lib/parser.js)

The parser just exports a class `Parser` with the `parse` method. The parse method uses the `parse` of the parser generated by pegjs. Easy Peasy.

```js
'use strict';

const parseFn = require('./../pegjs-parser').parse;

class Parser {
    parse(sql) {
        return parseFn(sql);
    }
}

module.exports = Parser;
```

