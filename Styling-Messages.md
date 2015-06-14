Linter comes with two default Message Types `Error` and `Warning`. If these types don't suite you and You want to create your own, Then it's easy as in pie.

All you have to do is add a type of your choice to the message object and add css for the lowercase version of that type, For example if the type is `Info` it's style would be

```css
/* Ref: https://github.com/atom/one-dark-ui/blob/master/styles/ui-variables.less */
@import "ui-variables";
atom-text-editor::shadow .linter-highlight, .linter-highlight{
  &.info {
    /* Style for the gutter and badge highlight */
    background-color: @background-color-info;
    color: white;
    .region {
      /* Style for the text editor highlight */
      border-bottom: 1px dashed @background-color-info;
    }
  }
}
```