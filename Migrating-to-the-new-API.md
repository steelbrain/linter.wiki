⚠️ ⚠️ ⚠️ The wiki docs have been deprecated in favor of [`/docs` in repo](https://github.com/steelbrain/linter/tree/master/docs) ⚠️ ⚠️ ⚠️ 

You no longer need to set `linter-package:true` in the package.json file. and init.coffee is an example of a main file.

**package.json**
```json
"providedServices": {
  "linter": {
    "versions": {
      "1.0.0": "provideLinter"
    }
  }
},
"dependencies": {
  "atom-linter": "^4.3.4"
}
```
***init.coffee***
```coffee
{CompositeDisposable} = require 'atom'

module.exports =
  config:
    executablePath:
      type: 'string'
      title: 'Some Executable Path'
      default: '/usr/local/bin/linter'
  activate: ->
    @subscriptions = new CompositeDisposable
    @subscriptions.add atom.config.observe 'linter-example.executablePath',
      (executablePath) =>
        @executablePath = executablePath
  deactivate: ->
    @subscriptions.dispose()
  provideLinter: ->
    helpers = require('atom-linter')
    provider =
      name: 'Some Linter'
      grammarScopes: ['source.js']
      scope: 'file' # or 'project'
      lintOnFly: false # must be false for scope: 'project'
      lint: (textEditor) =>
        filePath = textEditor.getPath()
        return helpers.exec(@executablePath, [filePath, '--json'], {stream: 'stdout'})
          .then(JSON.parse)
          .then (contents) ->
            return contents.map (error) ->
              return {
                type: error.msgType,
                text: error.message,
                filePath: filePath,
                range:[ # Atom expects ranges to be 0-based
                  [error.lineStart - 1, error.charStart - 1],
                  [error.lineEnd - 1, error.charEnd]
                ]
              }
```
