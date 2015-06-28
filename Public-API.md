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

```js
type Linter = shape(
  grammarScopes: array<string>
  scope: enum{'file', 'project'}
  lintOnFly: bool
  lint: function<TextEditor>
)
type Message = shape(
  type: string,
  text?: string,
  html?: string,
  filePath?: string,
  range?: Range,
  trace?: Array<Trace>
)

class Linter{
  views: LinterViews
  commands: LinterCommands

  addLinter(linter: Linter): void
  deleteLinter(linter: Linter): void
  hasLinter(linter: Linter): bool
  getLinters(): Set<Linter>
  onDidChangeProjectMessages(Callback: Function<Map<Linter, array<Message>>): void
  getProjectMessages(): Map<Linter, array<Message>>
  setProjectMessages(linter: Linter, messages: array<Message>): void
  deleteProjectMessages(linter: Linter): void
  getActiveEditorLinter(): ?EditorLinter
  getEditorLinter(textEditor: TextEditor): ?EditorLinter
  eachEditorLinter(callback: Function<EditorLinter>): void
  observeEditorLinters(callback: Function<EditorLinter>): Disposible
}
class EditorLinter{
  toggleStatus(): void
  getStatus(): bool
  setStatus(status: bool): void
  getMessages(): Map<Linter, array<Message>>
  deleteMessages(linter: Linter): void
  setMessages(linter: Linter, array<Message>): void
  onDidUpdate(callback: Function<Map<Linter, array<Message>>>): Disposible
  onDidDestroy(callback: Function): Disposible
  lint(): void
}
class LinterViews{
  getMessages(): array<Message>
  setPanelVisibility(status: Bool): void // It hides the panel workspace
  setShowPanel(status: Bool): void // It hides the panel element and persists in settings
  setShowBubble(status: Bool): void
  setUnderlineIssues(status: Bool): void
  render(): void
}
class LinterCommands {
  toggleLinter(): void // Toggles the active editor linter
  lint(): void
  nextError(): void // Points the user cursor to next error location
}
```