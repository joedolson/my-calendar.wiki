
Filter the HTML output of default list presets.

## Auto-generated Example

```php
add_filter(
   'mc_preset_template',
    function(
        {string} $template,
        {string} $type
    ) {
        // Your code here.
        return $template;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$template` The HTML and template tags used to construct a template preset.
- *`{string}`* `$type` The template preset type selected.

## Files

- [src/my-calendar-templates.php:182](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L182)
```php
apply_filters( 'mc_preset_template', $template, $type )
```



[← All Hooks](Hooks)
