It is possible to add plugins to the framework! To add a plugin, simple drop the folder containing your plugin into the 'plugins' folder. Any plugin in that folder is active, so watch out. As soon as you add it, it's running.

A plugin structure is fairly easy. You'll want a file (any name except 'index.php') for any actions, filters, etc. this will get auto loaded by the framework. You'll also want a folder named 'api' for all your custom API endpoints. Note that it **needs to be named 'api'**! otherwise, the loader might load your API endpoint files before the API framework files are loaded!

That's it! Your plugin will have access to adding APIs, the DB manager & interface, and can add actions/filters to the framework as needed.
