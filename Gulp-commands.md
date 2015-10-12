> Here you can find all the available commands from `gulp` some of them can make your life more easier. 

# Commands
- [Default task](#default-task)
- [sass compilation](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-sass-compilation)
 - [styles](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-sass-compilation#styles)
 - [styles:minify](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-sass-compilation#stylesminify)
 - [styles:combine](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-sass-compilation#stylescombine)
- [JS Compilation](#js-compilation)
- [Watch tasks](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-Watch-tasks)
 - [watch:all](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-Watch-tasks#watchall)
 - [watch:php](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-Watch-tasks#watchphp)
 - [watch:js](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-Watch-tasks#watchjs)
 - [watch:sass](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-Watch-tasks#watchsass)
- [Continuous Integration](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-Continuous-Integration-(CI))
 - [ci](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-Continuous-Integration-(CI)#ci)
 - [php:ci](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-Continuous-Integration-(CI)#phpci)
 - [js:ci](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-Continuous-Integration-(CI)#jsci)
 - [js:hint-ci](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-Continuous-Integration-(CI)#jshint-ci)
 - [js:cs-ci](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-Continuous-Integration-(CI)#jscs-ci)

# Default task

This task is executed when you run: 

```shell
gulp
```

On your terminal, this tasks do the following: 

1. Compiles and creates the `JS` files.
2. Compiles and creates the `CSS` files from the `sass` files
3. Keep watching any change on any `.js` or `.scss` file to execute again task number 1 and 2.

**Note: You can stop this command with: `ctrl + c`.**

# JS Compilation