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
- [Continuous Integration](#continuous-integration-ci)
 - [ci](#ci)
 - [php:ci](#phpci)
 - [js:ci](#jsci)
 - [js:hint-ci](#jshint-ci)
 - [js:cs-ci](#jscs-ci)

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


# Continuous Integration (CI)

For CI we have validation for PHP and JS files, for PHP we follow the [code standard from Wordpress](https://make.wordpress.org/core/handbook/best-practices/coding-standards/php/) and for the JS we follow the standard from [airbnb](https://github.com/airbnb/javascript). 

This will allow you to integrate your project with travis to have consistent code across the project. 

## ci

This tasks execute `js:ci` and `php:ci` (more information about this tasks below) in order to validate the code standard from php and JS. if there is an error this tasks will exit the gulp tasks with exit code of `1` this maybe useful for travis. 

### Usage

```shell
gulp ci
```

## php:ci

This task will run the validation of the code standard in the specified in the array `phpFiles`, this array of files can be modified in the `gulpfile.js` in order to exclude or add more files. 

Will validate agains the rules from the PHPSniffer to see if the code matches the rules from WP Standard for PHP. It will exit with code `1` and generate an error in the gulp execution. 

### Usage

```shell
gulp php:ci
```

## js:ci

This task will run the validation of the code standard in the specified in the array `jsFiles` this array of files, can be modified in the `gulpfile.js` in order to exclude or add more files. 

Will validate agains the rules from the `.jshintrc` and `.jscsrc` to see if the code matches the rules from airbnb for the JS files. It will exit with code `1` and generate an error in the gulp execution. 

### Usage

```shell
gulp js:ci
```

This task depend in another two tasks: 

## js:hint-ci

Will validate agains the rules from the `.jshintrc`  to see if the code matches the rules from airbnb for the JS files. It will exit with code `1` and generate an error in the gulp execution.

### Usage

```shell
gulp js:hint-ci
``` 

## js:cs-ci

Will validate agains the rules from the `.jscsrc`  to see if the code matches the rules from airbnb for the JS files. It will exit with code `1` and generate an error in the gulp execution.

### Usage

```shell
gulp js:hint-ci
``` 