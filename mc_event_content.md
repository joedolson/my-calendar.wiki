
Filter details output.

## Auto-generated Example

```php
add_filter(
   'mc_event_content',
    function(
        {string} $details,
        {object} $event,
        {string} $type,
        {string} $time
    ) {
        // Your code here.
        return $details;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$details` HTML content.
- *`{object}`* `$event` My Calendar event object.
- *`{string}`* `$type` View type.
- *`{string}`* `$time` View timeframe.

## Returns

`{string}` 

## Files

- [src/templates/legacy-functions.php:357](https://github.com/joedolson/my-calendar/blob/master/src/templates/legacy-functions.php#L357)
```php
apply_filters( 'mc_event_content', $details, $event, $type, $time )
```



[← All Hooks](Hooks)
