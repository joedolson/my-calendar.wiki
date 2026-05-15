
Filter the results of a check for time/location conflicts.

## Auto-generated Example

```php
add_filter(
   'mcs_check_conflicts',
    function(
        {array|bool} $conflicts,
        {array} $post
    ) {
        // Your code here.
        return $conflicts;
    },
    10,
    2
);
```

## Parameters

- *`{array|bool}`* `$conflicts` False if no conflicts, array of conflicting events if found.
- *`{array}`* `$post` Query.

## Returns

`{array|bool}` 

## Files

- [src/my-calendar-event-editor.php:2519](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L2519)
```php
apply_filters( 'mcs_check_conflicts', $conflicts, $post )
```



[← All Hooks](Hooks)
