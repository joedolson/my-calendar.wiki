
Filter timezone offset applied when displaying events. Can fix issues with an incorrect server time.

## Auto-generated Example

```php
add_filter(
   'mc_filter_offset',
    function( {string} $offset ) {
        // Your code here.
        return $offset;
    }
);
```

## Parameters

- *`{string}`* `$offset` Timezone offset format -HH:MM:SS.

## Returns

`{string}` 

## Files

- [src/my-calendar-events.php:129](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-events.php#L129)
```php
apply_filters( 'mc_filter_offset', $offset )
```



[← All Hooks](Hooks)
