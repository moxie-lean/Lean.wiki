> Here you can find all the available commands from `gulp` some of them can make your life more easier. 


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

# Watch tasks

### watch:all

This tasks review all changes in the `.php`, `.js` and `.css` files and for every change in any of those files do the following: 

1. For any change on a `.php` file will run the `php:lint`task to see if there is any code standard error in the `php` files.
2. For any change on a `.js` file will creates the latest version of the compiled `js` and minifed version as well.
3. For any change on a `.scss` file will compile this files and creates the css version of those.

#### Usage

```shell
gulp watch:all
```

**Note: You can stop this command with: `ctrl + c`.**

### watch:php

This command do only one single thing and this is watch any change on a `.php` file, if there is a new change then will run the `php:lint`task to see if there is any code standard error in the `php` files.

#### Usage

```shell
gulp watch:php
```

**Note: You can stop this command with: `ctrl + c`.**

### watch:js

This command do only one single thing and this is watch any change on a `.js` file, if there is a new change then will run the `js`task to create two `.js` files, from all other files: 

- one unminifed version with all the combination from the other `js` files with a source map (for development).
- and minified version from the last one mentioned above, without a source map (for production).

#### Usage

```shell
gulp watch:js
```

**Note: You can stop this command with: `ctrl + c`.**

### watch:sass

This command do only one single thing and this is watch any change on a `.scss` file, if there is a new change then will run the `styles`task to create two `.css` files, from all compilation of sass: 

- An unminifed and uncompress version of css with a source map (for development).
- Minified and compress version of csss without a source map (for production).

#### Usage

```shell
gulp watch:sass
```

**Note: You can stop this command with: `ctrl + c`.**