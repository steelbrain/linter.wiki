Linter comes with two default Message Types `Error` and `Warning`. If these types don't suite you and You want to create your own, Then it's easy as in pie.

All you have to do is add a type of your choice to the message object and add css for the lowercase version of that type, For example if the type is `Info` it's style would be

```css
atom-text-editor::shadow .linter-highlight, .linter-highlight{
  &.info {
    /* Style for the gutter and badge highlight */
    background-color: @background-color-error;
    color: white;
    .region {
      /* Style for the text editor highlight */
      border-bottom: 1px dashed @background-color-error;
    }
  }
}
```