Linter's self service provides an API to External Packages to manipulate Linter's messages, or subscribe to message events or more.

#### Defining a consumer
You'll need to add this in your package's package.json file
```js
"consumedServices": {
  "linter-plus-self": {
    "versions": {
      "1.0.0": "consumeLinter"
    }
  }
}
```
You'll be provided with Linter's main instance in your main file's consumeLinter method
```js
module.exports = myPackage =
  activate: ->
    console.log "My Package Activated"
  consumeLinter: (linter) ->
    console.log linter.getLinters().size
```

#### API

Write something here