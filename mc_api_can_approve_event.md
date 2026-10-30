
Filter whether the API can approve the event.

## Auto-generated Example

```php
add_filter(
   'mc_api_can_approve_event',
    function(
        bool $api_approved,
        int $event_author,
        array $post
    ) {
        // Your code here.
        return $api_approved;
    },
    10,
    3
);
```

## Parameters

- *`bool`* `$api_approved` Whether the API can approve the event. Default false.
- *`int`* `$event_author` Event author ID.
- *`array`* `$post` Submitted query.

## Returns

`bool` 

## Files

- [my-calendar-event-editor.php:2497](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L2497)
```php
apply_filters( 'mc_api_can_approve_event', false, $event_author, $post )
```



[← All Hooks](Hooks)
