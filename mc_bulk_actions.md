
Filter Event manager bulk actions.

## Auto-generated Example

```php
add_filter(
   'mc_bulk_actions',
    function( array $bulk_actions ) {
        // Your code here.
        return $bulk_actions;
    }
);
```

## Parameters

- *`array`* `$bulk_actions` Array of bulk actions currently available.

## Files

- [src/my-calendar-event-manager.php:486](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-manager.php#L486)
```php
apply_filters( 'mc_bulk_actions', $bulk_actions )
```



[← All Hooks](Hooks)
