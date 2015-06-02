The Linter API allows you to lint you to lint files of different specified scopes.

#### Defining a provider
You will need to add this to your package.json file
```js
"providedServices": {
  "linter-plus": {
    "versions": {
      "0.1.0": "provideLinter"
    }
  }
}
```

and You should return an object like this from your provideLinter function

```coffee
provider =
  scopes: ['source.js', 'source.php']
  scope: 'file' # or 'project'
  lintOnFly: false # must be false for scope: 'project'
  lint: (textEditor, textBuffer)->
    return new Promise (resolve, reject)->
      Message = {type: 'Error', message: 'Something went wrong', position:[[1,0], [1,1]]}
      resolve([message])
```

If you think that you don't need to be asynchronous, then You can return the direct results instead of returning a Promise.

#### Messages

Linters should return an array of `Error`s and `Warning`s.

```js
// Error/Warning
{
  type: String, // "Error" or "Warning"
  message: ?String,
  html: ?String,
  file: ?String,
  position: ?Range,
  trace: ?array<Trace>
}
```

`Trace` is an optional type that you embed inside an `Error` or `Warning`.

TODO: Document what you might use a Trace for. Maybe with an example?

```js
// Trace
{
  type: "Trace",
  message: ?String,
  html: ?String,
  file: String,
  position: ?Range
}
```
