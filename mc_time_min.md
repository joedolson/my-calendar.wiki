
Set the earliest time an event can be scheduled for.

## Auto-generated Example

```php
add_filter(
   'mc_time_min',
    function( string $min ) {
        // Your code here.
        return $min;
    }
);
```

## Parameters

- *`string`* `$min` Time string. Default 00:00.

## Returns

`string` 

## Files

- [my-calendar-event-editor.php:3055](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L3055)
```php
apply_filters( 'mc_time_min', '00:00' )
```



[← All Hooks](Hooks)
