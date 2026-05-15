
Link to return if an event's link has expired. Default empty string.

## Auto-generated Example

```php
add_filter(
   'mc_event_expired_link',
    function(
        {string} $link,
        {object} $event
    ) {
        // Your code here.
        return $link;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$link` String to return if event link is expired.
- *`{object}`* `$event` Event object.

## Returns

`{string}` Link or empty string.

## Files

- [src/my-calendar-templates.php:1281](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L1281)
```php
apply_filters( 'mc_event_expired_link', '', $event )
```



[← All Hooks](Hooks)
