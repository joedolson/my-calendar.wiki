
Customize event title in single view.

## Auto-generated Example

```php
add_filter(
   'mc_single_event_title',
    function(
        string $event_title,
        object $event
    ) {
        // Your code here.
        return $event_title;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$event_title` Event title.
- *`object`* `$event` My Calendar event object.

## Returns

`string` 

## Files

- [my-calendar-output.php:635](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L635)
```php
apply_filters( 'mc_single_event_title', $event_title, $event )
```



[← All Hooks](Hooks)
