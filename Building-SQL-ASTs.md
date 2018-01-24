Saibaba Vinayakaya namaha! Saraswati devi

### What is an AST?

An [AST](https://en.wikipedia.org/wiki/Abstract_syntax_tree) is an acronym for an Abstract Syntax Tree.

Before we understand what an AST is - we need to understand what code is.

#### Well, what is code?

All code is - is a bunch of characters.

You and I as developers, type in a bunch of characters in to a file and say - this is my code. Its beautiful.

However, this code is constrained. 

What i mean by that it follows the rules of the language you chose to write that code in.

You get to only choose the keywords, operators, types, code constructs(such as if-else, while, function, class etc) from the language's definition.

Nothing more, nothing less.

And you build an application. 

All the application's code resides in a set of files.

#### Code is data

From the eyes of the compiler, code is just data.

We send code files to a compiler as input.

And the compiler does whatever it is designed to do.

Given a code file, since it is just data, the compiler can read the contents of the file and represent this data as something else.

An AST is the representation of code in a structured format.

The compiler "parses" the code into this format.

Technically, the component of the compiler that does this "parsing" is called the `parser`.

AST is just a data structure.

Given such a data structure, any tool can work with this data structure.

Most static analysis tools work with ASTs.

### Sql to AST

Going back to our `flora-sql-parser` tool, it

* takes in SQL Code as a string
* parses it.
* and produces an AST.

Let's observe some queries.

##### Query 1

```gerkhin
Given I have a table called Employee
And I want the column EmployeeName
```

##### SQL

```sql
SELECT EmployeeName from Employee
```

##### Parser

```js
const util = require('util');

const Parser = require("flora-sql-parser").Parser;
const parser = new Parser();
const ast = parser.parse("SELECT EmployeeName FROM Employee");

console.log(util.inspect(ast, false, null));
```

##### AST

```js
{ type: 'select',
  options: null,
  distinct: null,
  columns:
   [ { expr: { type: 'column_ref', table: null, column: 'EmployeeName' },
       as: null } ],
  from: [ { db: null, table: 'Employee', as: null } ],
  where: null,
  groupby: null,
  having: null,
  orderby: null,
  limit: null }
```


##### Query 2

```gerkhin
Given I have a table called Students
And I want all its data
```

##### SQL

```sql
SELECT * FROM from Students
```

##### Parser

```js
const util = require('util');

const Parser = require("flora-sql-parser").Parser;
const parser = new Parser();
const ast = parser.parse("SELECT EmployeeName FROM Employee");

console.log(util.inspect(ast, false, null));
```

##### AST

```js
{ type: 'select',
  options: null,
  distinct: null,
  columns: '*',
  from: [ { db: null, table: 'Students', as: null } ],
  where: null,
  groupby: null,
  having: null,
  orderby: null,
  limit: null }
```


### So why the ASTs? Why should i care?

Let us say we are writing a program.

Inside our program, we need to talk to a SQL store.

It is easy for us to compose simple queries.

For example, our queries 1 and 2 were so simple.

Just a select here and a select there.

But let us say that if a table has a 100 columns.
And we want `where` clauses, `group by`'s and `order by`'s,
And let's say we have a bunch of such tables whose columns are all different.
And we can only know what type of query we have to run at runtime.

Suddenly everything is real complicated.

Building all those queries as strings would be super complicated and error prone.

Instead if we could just build an object and let someone else take care of - building the query part,
then that would be awesome.

The ASTs are just to help us with that.

We could build the AST up and the parser can build the query for us.

But now, we have an even bigger challenge on our plates.

How should we build the AST?

