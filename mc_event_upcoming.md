
Filter upcoming events list item output.

## Auto-generated Example

```php
add_filter(
   'mc_event_upcoming',
    function(
        {string} $item,
        {object} $event
    ) {
        // Your code here.
        return $item;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$item` List item HTML for upcoming event.
- *`{object}`* `$event` Event object.

## Returns

`{array}` Array of event listing arguments.

## Files

- [src/templates/legacy-functions.php:445](https://github.com/joedolson/my-calendar/blob/master/src/templates/legacy-functions.php#L445)
```php
apply_filters( 'mc_event_upcoming', $prepend . $item . $append, $event )
```



[← All Hooks](Hooks)
