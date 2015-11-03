> Here you can find all the available commands from `gulp` some of them can make your life more easier. 

# Commands
- [Default task](#default-task)
- [assets task](#assets-task)
- [sass compilation](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-sass-compilation)
 - [styles](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-sass-compilation#styles)
 - [styles:minify](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-sass-compilation#stylesminify)
 - [styles:combine](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-sass-compilation#stylescombine)
- [JS Compilation](https://github.com/moxienyc/Moxie-Lean/wiki/%5Bgulp%5D-JS-Compilation)
 - [js](https://github.com/moxienyc/Moxie-Lean/wiki/%5Bgulp%5D-JS-Compilation#js)
 - [js:minify](https://github.com/moxienyc/Moxie-Lean/wiki/%5Bgulp%5D-JS-Compilation#jsminify)
 - [js:combine](https://github.com/moxienyc/Moxie-Lean/wiki/%5Bgulp%5D-JS-Compilation#jscombine)
 - [js:lint](https://github.com/moxienyc/Moxie-Lean/wiki/%5Bgulp%5D-JS-Compilation#jslint)
 - [js:hint](https://github.com/moxienyc/Moxie-Lean/wiki/%5Bgulp%5D-JS-Compilation#jshint)
 - [js:cs](https://github.com/moxienyc/Moxie-Lean/wiki/%5Bgulp%5D-JS-Compilation#jscs)
 - [js:hint-ci](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-Continuous-Integration-(CI)#jshint-ci)
 - [js:cs-ci](https://github.com/moxienyc/Moxie-Lean/wiki/%5BGulp%5D-Continuous-Integration-(CI)#jscs-ci)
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

# Assets task

This task is executed when you run: 

```shell
gulp assets
```

This task does two things compiles the sass files into CSS files and creates a unique JS file. Executes the `gulp js` and the `gulp styles` tasks in one single command.