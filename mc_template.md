
Filter a rendered My Calendar template after parsing.

## Auto-generated Example

```php
add_filter(
   'mc_template',
    function(
        {string} $template,
        {array} $array,
        {string} $type,
        {object} $event
    ) {
        // Your code here.
        return $template;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$template` Formatted HTML output of a template.
- *`{array}`* `$array` Array of arguments passed to template.
- *`{string}`* `$type` Type of view being rendered.
- *`{object}`* `$event` Event object.

## Returns

`{string}` Formatted HTML.

## Files

- [src/my-calendar-templates.php:144](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L144)
```php
apply_filters( 'mc_template', $template, $data, $meta_type, $event )
```



[← All Hooks](Hooks)
