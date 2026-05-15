
Filter event content inside wrapper.

## Auto-generated Example

```php
add_filter(
   'mc_inner_content',
    function(
        {string} $detail,
        {object} $event,
        {string} $type,
        {string} $time
    ) {
        // Your code here.
        return $detail;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$detail` HTML with event data.
- *`{object}`* `$event` My Calendar event object.
- *`{string}`* `$type` View type.
- *`{string}`* `$time` View timeframe.

## Returns

`{string}` Returning any non-empty string will shortcircuit template drawing.

## Files

- [src/my-calendar-templates.php:79](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L79)
```php
apply_filters( 'mc_inner_content', $data[ $field ], $event, $meta_type, '' )
```

- [src/templates/legacy-functions.php:344](https://github.com/joedolson/my-calendar/blob/master/src/templates/legacy-functions.php#L344)
```php
apply_filters( 'mc_inner_content', $details, $event, $type, $time )
```



[← All Hooks](Hooks)
