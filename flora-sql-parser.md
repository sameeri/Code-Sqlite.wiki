Saibaba Vinayakaya Namaha! Saraswati devi

### Objective

We use `flora-sql-parser` in our project. But, it does not have any documentation to it, which is very sad.
So we want to build our own docs.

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