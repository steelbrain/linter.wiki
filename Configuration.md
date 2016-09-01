⚠️ ⚠️ ⚠️ The wiki docs have been deprecated in favor of [`/docs` in repo](https://github.com/steelbrain/linter/tree/master/docs) ⚠️ ⚠️ ⚠️ 

# Configuring AtomLinter
There are all sorts of useful changes you can make to how the AtomLinter behaves. You can tweak most of its behaviour by adding lines to your Atom config: `config.cson`. 


__Note by @steelbrain:__ The configs in this wiki are outdated. Feel free to edit them and make them up to date.

## Configurable settings:
- **`lintOnFly`:** *(Default: `true`)* Lint files while typing, without the need to save them 
- **`showErrorPanel`:** *(Default: `true`)* Show Error Panel at the bottom
- **`showErrorTabLine`:** *(Default: `false`)* Show Line tab in Bottom Panel
- **`showErrorTabProject`:** *(Default: `true`)* Show Project tab in Bottom Panel
- **`showErrorInline`:** *(Default: `true`)* Show inline tooltips for errors
- **`underlineIssues`:** *(Default: `true`)* Underline Issues
- **`statusIconPosition`:** *(Default: `'Left'`)* Position of Status Icon on Bottom Bar

### An example of some configuration in `config.cson`:
```coffee-script
# ... rest of the file ...
linter:
  lintOnFly: false # Do not lint while typing, but only on save
  showErrorPanel: false # Do not show the error panel at the bottom of the page
```