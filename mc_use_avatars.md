
Filter to enable or disable avatars.

## Auto-generated Example

```php
add_filter(
   'mc_use_avatars',
    function(
        {bool} $avatars,
        {object} $event
    ) {
        // Your code here.
        return $avatars;
    },
    10,
    2
);
```

## Parameters

- *`{bool}`* `$avatars` false to disable avatars.
- *`{object}`* `$event` My Calendar event object.

## Returns

`{bool}` 

## Files

- [src/my-calendar-templates.php:2039](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L2039)
```php
apply_filters( 'mc_use_avatars', true, $event )
```



[← All Hooks](Hooks)
