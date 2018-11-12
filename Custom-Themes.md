Building a custom theme is relatively easy. Apart from the template building in React/Vue/whatever framework you want, there are only a couple extra steps to get it working within the framework.

## Required files

* 'index.php' this will be loaded as the file on the front end of the site. 
* 'admin.php' this will be loaded in the admin view. This can be used to set any default theme options, or any other chores your theme may need to perform. 

### index.php

This is where you'll register any templates. Bare minimum, you'll want to register a callback for the `body` that will then include your template to be displayed. Example: 

```
add_action('body', function() {
  include 'templates/body.php';
});
```

### admin.php

While you don't need to have anything in the admin file, you should add it to keep the framework happy. The only action fired is the `admin_set_defaults` hook.