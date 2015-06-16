Writing Linters using New API
=============================
__Note:__ You don't need to set `linter-package` in the package.json file. and init.coffee is an example of a main file.

**package.json**
```json
"providedServices": {
  "linter": {
    "versions": {
      "0.3.0": "provideLinter"
    }
  }
}
```
***init.coffee***
```coffee
{CompositeDisposable} = require('atom')

module.exports =
  config:
    executablePath:
      type: 'string'
      title: 'Some Executable Path'
      default: '/usr/local/bin/linter'
  activate: ->
    @subscriptions = new CompositeDisposable
    @subscriptions.add atom.config.observe 'linter-example.executablePath', (executablePath) =>
      @executablePath = executablePath
  deactivate: ->
    @subscriptions.dispose()
  provideLinter: ->
    ChildProcess = require('child_process')
    provider =
      grammarScopes: ['source.js']
      scope: 'file' # or 'project'
      lintOnFly: false # must be false for scope: 'project'
      lint: (textEditor) =>
        return new Promise (resolve, reject) =>
          filePath = textEditor.getPath()
          ChildProcess.exec(@executablePath, [filePath, '--json'], function(err, stdout, stderr){
            Info = JSON.parse(stdout)
            return resolve([]) if Info.passed
            Messages = []
            Info.errors.forEach (error) ->
              Messages.push({
                type: error.type,
                text: error,
                filePath: (error.file || filePath),
                range: [
                  # Atom expects ranges to be 0-based
                  [error.lineStart - 1, error.charStart - 1],
                  [error.lineEnd - 1, error.charEnd]
                ]
              })
            Resolve(Messages)
          })

```