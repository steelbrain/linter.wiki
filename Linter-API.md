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
  scope: 'file' // or 'project'
  lintOnFly: false # must be false for scope: 'project'
  lint: (TextEditor, TextBuffer)->
    return new Promise (Resolve, Reject)->
      Message = {Type: 'Error', Message: 'Something went wrong', Position:[[1,0], [1,1]], Trace: []}
      Resolve([Message])
```

If you think that you don't need to be asynchronous, then You can return the direct results instead of returning a Promise.

#### Messages

Linters should return an array of `Error`s and `Warning`s.

```js
// Error/Warning
{
  Type: ?String, // "Error" or "Warning"
  Message: ?String,
  HTML: ?String,
  File: String,
  Position: ?Range,
  Trace: ?array<Trace>
}
```

`Trace` is an optional type that you embed inside an `Error` or `Warning`.

TODO: Document what you might use a Trace for. Maybe with an example?

```js
// Trace
{
  Type: "Trace",
  Message: ?String,
  HTML: ?String,
  File: String,
  Position: ?Range
}
```
