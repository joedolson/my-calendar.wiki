
Filter whether an event is visible to the current user.

## Auto-generated Example

```php
add_filter(
   'mc_user_can_see_private_events',
    function(
        {bool},
        {object} $event
    ) {
        // Your code here.
        return {bool};
    },
    10,
    2
);
```

## Parameters

- `{bool}` $can_see 'true' if the event should be shown. Other variable names: `$is_user_logged_in`
- *`{object}`* `$event` Event object.

## Returns

`{bool}` 

## Files

- [src/includes/conditionals.php:307](https://github.com/joedolson/my-calendar/blob/master/src/includes/conditionals.php#L307)
```php
apply_filters( 'mc_user_can_see_private_events', is_user_logged_in(), $event )
```



[← All Hooks](Hooks)
