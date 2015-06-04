Linter comes with three default Message Types `Error`, `Warning` and `Trace`. If these types don't suite you and You want to create your own, Then it's easy as in pie.

All you have to do is add a type of your choice to the Messages
```
{
  Type: "Typo"
  Message: ?String,
  HTML: ?String,
  File: ?String,
  Position: ?Range,
  ?Trace: array<Trace>
}
```
Linter will automatically add classes to the error messages of type `Typo` like `line-number-type` and `highlight-typo`. So You can use these classes to style it.

```css
atom-text-editor::shadow .line-number-typo {
  background-color: #c00 !important;
}
atom-text-editor::shadow .highlight-typo .region {
  border-bottom: 1px dashed #c00 !important;
}
```