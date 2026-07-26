
Filter imported event to customize what gets added to database. Return false to skip event.

## Auto-generated Example

```php
add_filter(
   'mc_imported_event_tribe',
    function( WP_Post $event = null ) {
        // Your code here.
        return null;
    }
);
```

## Parameters

- *`WP_Post|null`* `$event` Array of event data passed to `mc_check_data`.

## Files

- [includes/tribe.php:116](https://github.com/joedolson/my-calendar/blob/master/includes/tribe.php#L116)
```php
apply_filters( 'mc_imported_event_tribe', $tribe_event )
```



[← All Hooks](Hooks)
