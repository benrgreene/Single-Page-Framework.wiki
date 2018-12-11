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

## ShortCodes

Shortcodes are always a useful tool. That's why there is a built in tool to process them! Here's the syntax:

```
let newContent = window.theme.processShortcode(content, shortcode, callback);
```

Here's the rundown. That `content` variable is the content you want to parse (say, post content). The `shortcode` variable is your shortcode tag (for the shortcode [my-test][/my-test], the variable equates to 'my-test'). The callback is a function to be called when an instance of the shortcode is found. And, the function returns the content with the shortcodes all parsed out.

Your callback should have one parameter. This is for the shortcode settings - an object with all parameters passed in the shortcode. For example, say we have the shortcode `[my-test date=12/10/2018 id=735][/my-test]`, the settings object will look like the following:

```
{
  date: '12/10/2018',
  id: 735
}
```

One other note: as of the current version, the shortcodes MUST have a closing tag, otherwise it won't parse the content correctly.