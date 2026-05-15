
Filter the selectable list of template options in settings.

Keys must start with 'list_preset_'. Use filter `mc_preset_template`
to return a template.

## Auto-generated Example

```php
add_filter(
   'mc_select_preset_templates',
    function( array $template_options ) {
        // Your code here.
        return $template_options;
    }
);
```

## Parameters

- *`array`* `$template_options` Array of key/value pairs with a preset type and description.

## Files

- [src/my-calendar-design.php:172](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-design.php#L172)
```php
apply_filters( 'mc_select_preset_templates', $template_options )
```



[← All Hooks](Hooks)
