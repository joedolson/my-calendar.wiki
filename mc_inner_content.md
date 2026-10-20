
Filter event content inside wrapper.

## Auto-generated Example

```php
add_filter(
   'mc_inner_content',
    function(
        string $detail,
        object $event,
        string $type,
        string $time
    ) {
        // Your code here.
        return $detail;
    },
    10,
    4
);
```

## Parameters

- *`string`* `$detail` HTML with event data.
- *`object`* `$event` My Calendar event object.
- *`string`* `$type` View type.
- *`string`* `$time` View timeframe.

## Returns

`string` Returning any non-empty string will shortcircuit template drawing.

## Files

- [my-calendar-templates.php:77](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L77)
```php
apply_filters( 'mc_inner_content', $data[ $field ], $event, $meta_type, '' )
```

- [templates/legacy-functions.php:345](https://github.com/joedolson/my-calendar/blob/master/templates/legacy-functions.php#L345)
```php
apply_filters( 'mc_inner_content', $details, $event, $type, $time )
```



[← All Hooks](Hooks)
