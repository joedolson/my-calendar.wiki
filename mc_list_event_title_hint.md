
Format a single title for display in multiple titles on list view.

## Auto-generated Example

```php
add_filter(
   'mc_list_event_title_hint',
    function(
        {string} $title,
        {object} $now,
        {array} $events
    ) {
        // Your code here.
        return $title;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$title` Event title.
- *`{object}`* `$now` Event object.
- *`{array}`* `$events` Array of event objects.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:1150](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1150)
```php
apply_filters( 'mc_list_event_title_hint', $cstate, $now, $events )
```

- [src/my-calendar-output.php:1178](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1178)
```php
apply_filters( 'mc_list_event_title_hint', strip_tags( wp_unslash( $now->event_title ), mc_strip_tags() ), $now, $events )
```



[← All Hooks](Hooks)
