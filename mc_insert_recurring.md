
Short circuit inserting a recurring event. Return true if event should not be inserted.

## Auto-generated Example

```php
add_filter(
   'mc_insert_recurring',
    function(
        {bool} $insert,
        {array} $data,
        {int} $id,
        {string} $context
    ) {
        // Your code here.
        return $insert;
    },
    10,
    4
);
```

## Parameters

- *`{bool}`* `$insert` True to skip inserting.
- *`{array}`* `$data` Event date info.
- *`{int}`* `$id` Event ID.
- *`{string}`* `$context` Type of recurring event.

## Returns

`{bool}` 

## Files

- [src/my-calendar-event-editor.php:3740](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L3740)
```php
apply_filters( 'mc_insert_recurring', false, $data, $id, $context )
```



[← All Hooks](Hooks)
