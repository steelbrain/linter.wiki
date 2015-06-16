Writing Linters using New API
=============================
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
    linterExecutablePath:
      type: 'string'
      title: 'Some Executable Path'
      default: '/usr/local/bin/linter'
  activate: ->
    @subscriptions = new CompositeDisposable
    @subscriptions.add atom.config.observe 'linter-stylint.stylintExecutablePath', (executablePath) =>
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
                file: (error.file || filePath),
                position: [
                  # Atom expects ranges to be 0-based
                  [error.lineStart - 1, error.charStart - 1],
                  [error.lineEnd - 1, error.charEnd]
                ]
              })
            Resolve(Messages)
          })

```
