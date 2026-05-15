
Fires when displaying an event image in the default template. Return false to show the template image rather than the theme's featured image.

## Auto-generated Example

```php
add_filter(
   'mc_override_featured_image',
    function(
        {bool} $return,
        {object} $event,
        {array} $data
    ) {
        // Your code here.
        return $return;
    },
    10,
    3
);
```

## Parameters

- *`{bool}`* `$return` True to return thumbnail in templates.
- *`{object}`* `$event` Event object.
- *`{array}`* `$data` Event template tags.

## Returns

`{bool}` 

## Files

- [src/my-calendar-output.php:859](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L859)
```php
apply_filters( 'mc_override_featured_image', $return, $event, $data )
```



[← All Hooks](Hooks)
