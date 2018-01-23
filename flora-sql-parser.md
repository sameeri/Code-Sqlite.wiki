Saibaba Vinayakaya Namaha! Saraswati devi

### Objective

We use `flora-sql-parser` in our project. But, it does not have any documentation to it, which is very sad.

So we want to build our own docs. :)

Lets get started.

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
* The project is a part of an ecosystem. Thus there are other projects such as flora, flora-sql-parser, flora-elasticsearch, flora-mongodb, flora-auth-jwt, flora-ql, flora-ql-compile, flora-csv, flora-cluster, flora-errors etc.
* [flora](https://github.com/godmodelabs/flora) is the root and acronyms for FLexible Open Rest Api. It is a tool to quickly build REST apis. The other projects support the root project.


#### Internals

* Firstly we can quickly observe the [package.json](https://github.com/godmodelabs/flora-sql-parser/blob/master/package.json) to understand the flora-sql-parser library's dependencies and build process.
* There are 3 major dependencies. 

```json
  "dependencies": {
    "flora-errors": "^0.7.0",
    "has": "^1.0.1",
    "pegjs": "^0.10.0"
  },
```

