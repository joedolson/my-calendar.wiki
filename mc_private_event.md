
Filter the privacy status of an event or category.

## Auto-generated Example

```php
add_filter(
   'mc_private_event',
    function(
        {bool} $status,
        {object} $event
    ) {
        // Your code here.
        return $status;
    },
    10,
    2
);
```

## Parameters

- *`{bool}`* `$status` true if an event is private, false if it is public.
- *`{object}`* `$event` A category or event object to test.

## Returns

`{bool}` 

## Files

- [src/includes/date-utilities.php:449](https://github.com/joedolson/my-calendar/blob/master/src/includes/date-utilities.php#L449)
```php
apply_filters( 'mc_private_event', $status, $event )
```



[← All Hooks](Hooks)
