
Filter whether a personal event is visible.

## Auto-generated Example

```php
add_filter(
   'mc_user_can_see_this_event',
    function(
        bool $can_see,
        object $event
    ) {
        // Your code here.
        return $can_see;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$can_see` true if the event should be shown.
- *`object`* `$event` Event object.

## Returns

`bool` 

## Files

- [includes/conditionals.php:293](https://github.com/joedolson/my-calendar/blob/master/includes/conditionals.php#L293)
```php
apply_filters( 'mc_user_can_see_this_event', $can_see, $event )
```



[← All Hooks](Hooks)
