
Filter updated event data prior to saving.

## Auto-generated Example

```php
add_filter(
   'mc_before_save_update',
    function(
        array $update,
        int $event_id
    ) {
        // Your code here.
        return $update;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$update` Updated event data.
- *`int`* `$event_id` Event ID.

## Returns

`array` 

## Files

- [my-calendar-event-editor.php:819](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L819)
```php
apply_filters( 'mc_before_save_update', $update, $event_id )
```



[← All Hooks](Hooks)
