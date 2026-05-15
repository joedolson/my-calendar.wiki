
Filter template for the `{details}` output. Default: `Details about {title}`.

## Auto-generated Example

```php
add_filter(
   'mc_details_template',
    function(
        {string} $e_template,
        {object} $event
    ) {
        // Your code here.
        return $e_template;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$e_template` String with template tags.
- *`{object}`* `$event` Event object.

## Returns

`{string}` Unparsed template.

## Files

- [src/my-calendar-templates.php:749](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L749)
```php
apply_filters( 'mc_details_template', $e_template, $event )
```



[← All Hooks](Hooks)
