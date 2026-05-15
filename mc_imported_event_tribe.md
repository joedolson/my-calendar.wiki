
Filter imported event to customize what gets added to database. Return false to skip event.

## Auto-generated Example

```php
add_filter(
   'mc_imported_event_tribe',
    function( {array} $event ) {
        // Your code here.
        return $event;
    }
);
```

## Parameters

- *`{array}`* `$event` Array of event data passed to `mc_check_data`.

## Returns

`{array|false}` 

## Files

- [src/includes/tribe.php:117](https://github.com/joedolson/my-calendar/blob/master/src/includes/tribe.php#L117)
```php
apply_filters( 'mc_imported_event_tribe', $tribe_event )
```



[← All Hooks](Hooks)
