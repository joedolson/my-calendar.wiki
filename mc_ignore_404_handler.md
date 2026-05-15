
Ignore the 404 handler that prevents access to dates outside of the calendar bounds.

## Auto-generated Example

```php
add_filter(
   'mc_ignore_404_handler',
    function( {bool} $ignore_bounds ) {
        // Your code here.
        return $ignore_bounds;
    }
);
```

## Parameters

- *`{bool}`* `$ignore_bounds` Default false.

## Files

- [src/my-calendar.php:243](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar.php#L243)
```php
apply_filters( 'mc_ignore_404_handler', false )
```



[← All Hooks](Hooks)
