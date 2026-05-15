
Filter URLS that should be refreshed in caches.

## Auto-generated Example

```php
add_filter(
   'mc_cached_pages_to_refresh',
    function(
        {array} $to_refresh,
        {string} $action,
        {array} $data,
        {int} $event_id,
        {int} $result
    ) {
        // Your code here.
        return $to_refresh;
    },
    10,
    5
);
```

## Parameters

- *`{array}`* `$to_refresh` Array of post IDs to clear cache on.
- *`{string}`* `$action` My Calendar action executing.
- *`{array}`* `$data` Data passed from event.
- *`{int}`* `$event_id` Event ID.
- *`{int}`* `$result` Result of calendar database query.

## Returns

`{array}` 

## Files

- [src/my-calendar-event-editor.php:3825](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L3825)
```php
apply_filters( 'mc_cached_pages_to_refresh', array( $mc_uri_id ), $action, $data, $event_id, $result )
```



[← All Hooks](Hooks)
