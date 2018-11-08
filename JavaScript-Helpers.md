There are some helpers for developing your custom themes that are always loaded into the pages. To access all the theme helpers, you'll need to use the `window.theme` wrapper object like such:

```
window.theme.someThemeVariable
```

Here's a breakdown of the different helpers:

## Get Posts
There is a function for getting all posts of an arbitrary type. It takes one _optional_ parameter (defaults to 'post') for the post type to retrieve. Will return a promise. 

Here's an example of getting all posts of the 'page' type, and logging the return data out:

```
let promise = window.theme.getPosts('page')
promise.then((data) => {
  console.log(data)
})
```