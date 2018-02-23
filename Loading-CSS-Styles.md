## Adding Styles
* Store your CSS files under `assets/css` in your theme.

## Loading Styles
* Inside your theme open `/app/assets/css-assets.php`
* Add a load_css() call. The first parameter is the URL to the CSS file. The second optional parameter is an array of arguments. [See arguments.](https://developer.wordpress.org/reference/functions/wp_enqueue_style/#parameters)
* If `handle` is not defined as an arg the URL parameter will be used.
* If `ver` is not defined as an arg the theme version will be used.

## Examples

If you simply need to load a CSS file you can do:

```php
