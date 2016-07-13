# Task

The `task` function is the fundamental unit to build pipelines.

It is provided with the default export of `bionode-waterwheel`:

```javascript
const waterwheel = require('bionode-waterwheel')
const task = waterwheel.task
// Or, with assignment destructuring:
// const { task } = waterwheel
```

## API

`task` takes two parameters: **props** and **actionCreator**:

```javascript
const myTask = task(props, actionCreator)
```

**props** is an object with the following structure:

```javascript
const props = {
  input: 'foo' // valid input, see below
  output: { file: 'bar.txt' } // valid output, see below
  name: 'My Task',
  alwaysRun: true // other options, see options
}
```

*input* and *output* **are required**. It is fine to run with no task name, a hashed one will be made for you. However, properly named tasks will help greatly reading pipeline output

**actionCreator** is a function that will be provided with a **resolved props object**. `actionCreator` should return a **stream**, **promise**, **curried callback**,  or **value**. If the action creator does not return a stream, it will be wrapped into a stream internal (e.g. `StreamFromPromise`). An example action creator is

```javascript
function actionCreator(resolvedProps) {
   const fs = require('fs')
   const intoStream = require('into-stream')
   const ws = intoStream(resolvedProps.input).pipe( fs.createWriteStream('bar.txt') )
   return ws
}
```

> *Note*
> 
> With assignment destructuring, you can write cleaner action creators.


## Input and Output

## Resolution

## Task Lifecycle