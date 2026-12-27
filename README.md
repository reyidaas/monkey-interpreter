# Monkey Interpreter

A TypeScript interpreter for the Monkey programming language. I followed Thorsten Ball’s [*Writing an Interpreter in Go*](https://interpreterbook.com/) and implemented the interpreter in TypeScript to learn how source code becomes a value.

## Try it in the REPL

Install Node.js and npm, then run the following from the repository root.

```sh
npm install
npm start
```

Enter this expression on one line. The result should be `42`.

```javascript
let twice = fn(x) { x * 2 }; twice(21);
```

## Run a file

Save this Monkey program as `example.monkey` in the repository root.

```javascript
let makeAdder = fn(x) {
  fn(y) { x + y };
};
let addTen = makeAdder(10);
puts(addTen(32));
```

```sh
npm run run -- example.monkey
```

The inner function keeps access to `x` after the outer function returns. Calling `addTen(32)` therefore prints `42`. The [file runner](src/run.ts) evaluates the program without printing its return value, so the example calls [`puts`](src/builtins.ts) explicitly.

## Follow an expression through the interpreter

Consider `2 + 3 * 4`. Where does the interpreter decide which operation comes first?

1. The [lexer](src/lexer.ts) turns the input into integers and operators.
2. The [parser](src/parser.ts) uses precedence to build an [abstract syntax tree](src/ast.ts) with multiplication nested inside addition.
3. The [evaluator](src/evaluator.ts) evaluates that nested expression to `12`, then adds `2`. The [runtime objects and environment](src/object.ts) represent values and name bindings.

The parser determines the grouping. The evaluator can then walk the tree without comparing operator precedence again.

## Tests

```sh
npm test
npm test -- parser
```

The [Jest suites](src/__tests__) cover the lexer, parser, syntax tree, runtime objects and evaluator. For a new operator, start with a parser test for grouping and an evaluator test for the resulting value.
