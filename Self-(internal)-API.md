⚠️ ⚠️ ⚠️ The wiki docs have been deprecated in favor of [`/docs` in repo](https://github.com/steelbrain/linter/tree/master/docs) ⚠️ ⚠️ ⚠️ 

Linter's self service provides an API to External Packages to manipulate Linter's messages, or subscribe to message events or more.

**Note**: Compatibility in self API is not guaranteed and can be broken at any point. We will however try to ping package authors which use the self API services being removed but no guarantees!!

#### Defining a consumer
You'll need to add this in your package's package.json file
```js
"consumedServices": {
  "linter-plus-self": {
    "versions": {
      "0.1.0": "consumeLinter"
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
  setMessages(linter: Linter, messages: array<Message>): void
  deleteMessages(linter: Linter): void
  getMessages(): array<Message>
  onDidUpdateMessages(callback:Function<{linter, messages, editor}>)
  getActiveEditorLinter(): ?EditorLinter
  getEditorLinter(textEditor: TextEditor): ?EditorLinter
  eachEditorLinter(callback: Function<EditorLinter>): void
  observeEditorLinters(callback: Function<EditorLinter>): Disposible
}
class EditorLinter {
  getMessages(): array<Message>
  onDidMessageAdd(callback: Function<Message>): Disposable
  onDidMessageDelete(callback: Function<Message>): Disposable
  onDidMessageChange(callback: Function<{type: enum{'add', 'delete'}, message: Message}>)
  onDidCalculateLineMessages(callback: Function): void
  onDidDestroy(callback: Function): void
}
class LinterViews {
  render({added, removed, messages}): void
  updateCounts(): void
  renderBubble(?editorLinter): void
}
class LinterCommands {
  toggleLinter(): void // Toggles the active editor linter
  lint(): void
  nextError(): void // Points the user cursor to next error location
}
```