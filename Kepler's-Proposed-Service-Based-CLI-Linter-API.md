The Linter API allows you to lint files of different specified scopes.

#### Defining a provider
You will need to add this to your package.json file
```json
"providedServices": {
  "linter:cli": {
    "versions": {
      "1.2.0": "provideCLI"
    }
  }
}
```

and You should return an object like this from your provideLinter function

__Note:__ You can return more than one providers at once by wrapping them in an Array.

```coffee
providerCLI =
  grammarScopes: ['source.js', 'source.php'] # May be '#' for any file. 
  scope: 'file' # or 'project'
  lintOnFly: false # must be false for scope: 'project'
  regex: /type:(.+) file:(.+) line:(.+) column:(.+) message:(.+)/ # http://regexr.com/
  type: 1 #Required: The index for the capture group finding issue type.
  file: 2 #Optional: The index for the capture group finding the file with an issue.
  range: [[3,4],[3,4]] #A range showing for the location of the issue, using the indexes of the regex.
  message: 5 #Optional: The index for the capture group finding the message of the issue.
  command: '' # The command run by the base linter, this will be added onto the executable set in `executablePath`. If your scope is 'file' the file will be added to the end, if the scope is 'project' a file will not be added to the end.
  errorStream: 'stderr' #Or stdout.
  executablePath: atom.config.observe 'my-package.myKey' # Please use Atom's Config API. Set the default of the config to a command, such as `flint`. This will allow users to set custom paths such as `/weirdbin/flint`.
  lint: (TextEditor) #And if all else fails you may override the lint function.
```