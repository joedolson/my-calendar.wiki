
Filter event title inside event heading.

## Auto-generated Example

```php
add_filter(
   'mc_heading_inner_title',
    function(
        string $inner_heading,
        string $event_title,
        object $event
    ) {
        // Your code here.
        return $inner_heading;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$inner_heading` Heading HTML and text.
- *`string`* `$event_title` Title as passed.
- *`object`* `$event` My Calendar event object.

## Returns

`string` 

## Files

- [my-calendar-output.php:510](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L510)
```php
apply_filters( 'mc_heading_inner_title', $wrap . $image . '<div class="event-title-container">' . trim( $event_title ) . '</div>' . $balance, $event_title, $event )
```



[← All Hooks](Hooks)
