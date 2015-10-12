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