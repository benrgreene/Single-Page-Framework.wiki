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