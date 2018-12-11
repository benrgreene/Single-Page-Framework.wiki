There are actions built into the backend of the site, similar to those of WordPress. Actions allow for adding callbacks during specific actions. Because this is meant to be a SPA framework, these aren't meant to be heavily used, and it's unlikely that there will ever be a plethora of actions. Most of the templating should be done via your frontend framework of choice. 

When adding a callback, you need to pass the action key, a callback, and (an optional) priority. The lower the number passed, the higher the priority.

Here's an example of adding an action:

```
add_action( 'scripts', function() {
  $url = get_site_base_url();
  ob_start(); ?>
    <script type="text/javascript" src="<?php echo $url; ?>assets/index.build.js"></script>
  <?php echo ob_get_clean();
});
```

Here are the current default actions:

* 'head': this is for adding info in the head tags
* 'critical-scripts': for adding any critical scripts
* 'body': the body of the page. 
* 'scripts': where most of your scripts should be loaded
* 'admin_set_defaults': This is fired in the admin page to allow themes to set theme options defaults and ensure any values that are needed in the DB are there
* 'load-apis': this is fired when the API loading/handling scripts are loaded 

It is also possible to use the actions as filters (and there is another function alias to make code cleaner: `add_filter()`). When adding a filter, you'll need to both add a parameter for your callback, and then return the same variable (albeit a different value) in your callback. Here's an example:

```
add_filter( 'default-post-types', function( $post_types ) {
  $post_types[] = 'memes';
  return $post_types;
});
```

You can apply filters to a variable by using the `filter()` function. You'll just need to pass in the filter name, and the variable to be filtered:

```
$post_types = filter( 'default-post-types', array( 'post' ) );
```