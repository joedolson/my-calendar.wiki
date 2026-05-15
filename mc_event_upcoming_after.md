
Closing elements for today's events list items. Default `</li>`.

## Auto-generated Example

```php
add_filter(
   'mc_event_upcoming_after',
    function(
        {string} $append,
        {string} $classes,
        {string} $date
    ) {
        // Your code here.
        return $append;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$append` Template HTML closing tag.
- *`{string}`* `$classes` Space-separated list of classes for the event.
- *`{string}`* `$date` Event date in Y-m-d H:i:s format.

## Returns

`{string}` HTML following each event in upcoming events lists.

## Files

- [src/templates/legacy-functions.php:417](https://github.com/joedolson/my-calendar/blob/master/src/templates/legacy-functions.php#L417)
```php
apply_filters( 'mc_event_upcoming_after', $append, $classes, $date )
```



[← All Hooks](Hooks)
