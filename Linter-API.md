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

Linter by default provides styling support for three types `Error`, `Warning` and `Trace`.

```js
// Error
{
  Type: "Error",
  Message: ?String,
  HTML: ?String,
  File: String,
  Position: ?Range,
  Trace: array<Trace>
}
// Warning
{
  Type: "Warning",
  Message: ?String,
  HTML: ?String,
  File: String,
  Position: ?Range,
  Trace: array<Trace>
}
// Trace
{
  Type: "Trace",
  Message: ?String,
  HTML: ?String,
  File: String,
  Position: ?Range
}
```
