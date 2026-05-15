
Filter how many days of newly added events will be included in ICS subscription links.

## Auto-generated Example

```php
add_filter(
   'mc_rss_feed_date_range',
    function( {int} $limit ) {
        // Your code here.
        return $limit;
    }
);
```

## Parameters

- *`{int}`* `$limit` Number of days. Default 90.

## Returns

`{int}` 

## Files

- [src/my-calendar-events.php:493](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-events.php#L493)
```php
apply_filters( 'mc_rss_feed_date_range', 90 )
```



[← All Hooks](Hooks)
