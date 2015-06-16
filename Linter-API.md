The Linter API allows you to lint you to lint files of different specified scopes.

#### Defining a provider
You will need to add this to your package.json file
```js
"providedServices": {
  "linter": {
    "versions": {
      "0.3.0": "provideLinter"
    }
  }
}
```

and You should return an object like this from your provideLinter function

__Note:__ You can return more than one providers at once by wrapping them in an Array.

```coffee
provider =
  grammarScopes: ['source.js', 'source.php']
  scope: 'file' # or 'project'
  lintOnFly: false # must be false for scope: 'project'
  lint: (textEditor)->
    return new Promise (resolve, reject)->
      Message = {type: 'Error', message: 'Something went wrong', position:[[0,0], [0,1]]}
      resolve([message])
```

If you think that you don't need to be asynchronous, then You can return the direct results instead of returning a Promise.

#### Messages

Linters should return an array of `Error`s and `Warning`s.

```js
// Error/Warning
{
  type: String, // "Error" or "Warning"
  text: ?String,
  html: ?String,
  filePath: ?String,
  range: ?Range,
  trace: ?array<Trace>
}
```

`Trace` is an optional type that you embed inside an `Error` or `Warning`.

It can be used to provide backtraces or reference to other files or ranges. This is how it looks like. Also note that you can provide any `type` attribute in the trace object.

![Screenshot](https://cloud.githubusercontent.com/assets/4278113/8051890/80620880-0e36-11e5-95de-0ac04cbdf66e.png)

```js
// Trace
{
  type: "Trace",
  text: ?String,
  html: ?String,
  filePath: String,
  range: ?Range
}
```