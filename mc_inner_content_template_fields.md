
Filter fields that `mc_inner_content` runs on in templates.

## Auto-generated Example

```php
add_filter(
   'mc_inner_content_template_fields',
    function(
        {array} $description_fields,
        {object} $event
    ) {
        // Your code here.
        return $description_fields;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$description_fields` Array of template tags containing event description data.
- *`{object}`* `$event` Event object.

## Returns

`{array}` 

## Files

- [src/my-calendar-templates.php:64](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L64)
```php
apply_filters( 'mc_inner_content_template_fields', $description_fields, $event )
```



[← All Hooks](Hooks)
