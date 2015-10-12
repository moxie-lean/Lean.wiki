> Here you can find all the available commands from `gulp` some of them can make your life more easier. 

# Commands
- [Default task](#default-task)
- [sass compilation](#sass-compilation)
 - [styles](#styles)
 - [styles:minify](#stylesminify)
 - [styles:combine](#stylescombine)
- [JS Compilation](#js-compilation)
- [Watch tasks](#watch-tasks)
 - [watch:all](#watchall)
 - [watch:php](#watchphp)
 - [watch:js](#watchjs)
 - [watch:sass](#watchsass)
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


# Watch tasks

## watch:all

This tasks review all changes in the `.php`, `.js` and `.css` files and for every change in any of those files do the following: 

1. For any change on a `.php` file will run the `php:lint`task to see if there is any code standard error in the `php` files.
2. For any change on a `.js` file will creates the latest version of the compiled `js` and minifed version as well.
3. For any change on a `.scss` file will compile this files and creates the css version of those.

### Usage

```shell
gulp watch:all
```

**Note: You can stop this command with: `ctrl + c`.**

## watch:php

This command do only one single thing and this is watch any change on a `.php` file, if there is a new change then will run the `php:lint`task to see if there is any code standard error in the `php` files.

### Usage

```shell
gulp watch:php
```

**Note: You can stop this command with: `ctrl + c`.**

## watch:js

This command do only one single thing and this is watch any change on a `.js` file, if there is a new change then will run the `js`task to create two `.js` files, from all other files: 

- one unminifed version with all the combination from the other `js` files with a source map (for development).
- and minified version from the last one mentioned above, without a source map (for production).

### Usage

```shell
gulp watch:js
```

**Note: You can stop this command with: `ctrl + c`.**

## watch:sass

This command do only one single thing and this is watch any change on a `.scss` file, if there is a new change then will run the `styles`task to create two `.css` files, from all compilation of sass: 

- An unminifed and uncompress version of css with a source map (for development).
- Minified and compress version of csss without a source map (for production).

### Usage

```shell
gulp watch:sass
```

**Note: You can stop this command with: `ctrl + c`.**
