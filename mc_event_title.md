
Customize event title in group views.

## Auto-generated Example

```php
add_filter(
   'mc_event_title',
    function(
        {string} $event_title,
        {object} $event,
        {string} $title,
        {string} $image
    ) {
        // Your code here.
        return $event_title;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$event_title` Event title.
- *`{object}`* `$event` My Calendar event object.
- *`{string}`* `$title` Title in event template array.
- *`{string}`* `$image` Category icon.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:654](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L654)
```php
apply_filters( 'mc_event_title', $event_title, $event, $tags['title'], $image )
```



[← All Hooks](Hooks)
