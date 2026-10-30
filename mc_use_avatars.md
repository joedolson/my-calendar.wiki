
Filter to enable or disable avatars.

## Auto-generated Example

```php
add_filter(
   'mc_use_avatars',
    function(
        bool $avatars,
        object $event
    ) {
        // Your code here.
        return $avatars;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$avatars` false to disable avatars.
- *`object`* `$event` My Calendar event object.

## Returns

`bool` 

## Files

- [my-calendar-templates.php:2062](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L2062)
```php
apply_filters( 'mc_use_avatars', true, $event )
```



[← All Hooks](Hooks)
