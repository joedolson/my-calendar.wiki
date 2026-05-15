
Filter the permalink slug for My Calendar events. Return value will be run through `sanitize_title()`.

## Auto-generated Example

```php
add_filter(
   'mc_event_permalink_slug',
    function(
        {string} $title,
        {array} $data
    ) {
        // Your code here.
        return $title;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$title` The event title, before sanitizing.
- *`{array}`* `$data` Array of event data.

## Files

- [src/my-calendar-event-editor.php:294](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L294)
```php
apply_filters( 'mc_event_permalink_slug', $title, $data )
```



[← All Hooks](Hooks)
