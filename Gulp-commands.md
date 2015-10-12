> Here you can find all the available commands from `gulp` some of them can make your life more easier. 

# Commands
- [Default task](#default-task)
- [sass compilation](#sass-compilation)
 - [styles](#styles)
 - [styles:minify](#stylesminify)
 - [styles:combine](#stylescombine)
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

# sass compilation

## styles

This tasks will compile the `.scss` files into `.css` files (2 files to be exact) it will: 

- Compile the sass files into one two single files: `style.css` and `style-min.css`.
- `style.css` has a source map for faster access to the original sass files and is unminified.
- `style-min.css` is the minified and compress version of the `css`.

### Usage

```shell
gulp styles
```

This tasks has `styles:minify` as one dependency, it will run `styles:minify` before execute the code of this task.

## styles:minify

This task will create a minified version of the `style.css` file this version is created to be used in production.

### Usage

```shell
gulp styles:minify
```

This tasks has `styles:combine` as one dependency, it will run `styles:combine` before execute the code of this task.

## styles:combine

This tasks will compile the `style.scss` file into `style.css` from `sass` into `css` output, also it will create the source map for this version only and it will add some auto prefixer for different browsers. 

### Usage

```shell
gulp styles:combine
```

The created map it will be saved on maps directory inside of the assets directory.

# JS Compilation