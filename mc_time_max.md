
Set the latest time an event can be scheduled for.

## Auto-generated Example

```php
add_filter(
   'mc_time_max',
    function( {string} $max ) {
        // Your code here.
        return $max;
    }
);
```

## Parameters

- *`{string}`* `$max` Time string. Default 00:00.

## Returns

`{string}` 

## Files

- [src/my-calendar-event-editor.php:2897](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L2897)
```php
apply_filters( 'mc_time_max', '00:00' )
```



[← All Hooks](Hooks)
