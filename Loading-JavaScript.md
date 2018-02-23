* Inside your theme open `/app/assets/js-assets.php`
* Add a load_js() call. The first parameter is the URL to the JS file. The second optional parameter is an array of arguments. [See arguments.](https://developer.wordpress.org/reference/functions/wp_enqueue_script/#parameters)
* If `handle` is not defined as an arg the URL parameter will be used.
* If `ver` is not defined as an arg the theme version will be used.