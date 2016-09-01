⚠️ ⚠️ ⚠️ The wiki docs have been deprecated in favor of [`/docs` in repo](https://github.com/steelbrain/linter/tree/master/docs) ⚠️ ⚠️ ⚠️ 

Linter comes with three default Message Types `Error`, `Warning` and `Trace`. If these types don't suit you and you want to create your own, it's as easy as pie.

All you have to do is add a type of your choice to the message object and add css for the lowercase version of that type, For example if the type is `Info` it's style would be

__Note:__ Spaces in Types are converted to dashes for css classes.

```css
/* Ref: https://github.com/atom/one-dark-ui/blob/master/styles/ui-variables.less */
@import "ui-variables";
atom-text-editor::shadow .linter-highlight, .linter-highlight {
  &.info {
    /* Style for Message Badges */
    &:not(.line-number) {
      background-color: @background-color-info;
      color: white;
    }
    /* Style for Gutter */
    .linter-gutter {
      color: @background-color-info;
    }
    /* Style for the text editor highlight */
    .region {
      border-bottom: 1px dashed @background-color-info;
    }
  }
}
```