
Filter array of controls shown on event editor.

## Auto-generated Example

```php
add_filter(
   'mc_filter_event_controls',
    function(
        {array} $controls,
        {string} $mode,
        {object} $event,
        {string} $position
    ) {
        // Your code here.
        return $controls;
    },
    10,
    4
);
```

## Parameters

- *`{array}`* `$controls` Array of HTML strings to output in header and footer of event editor.
- *`{string}`* `$mode` Context of event editing page.
- *`{object}`* `$event` Event data.
- *`{string}`* `$position` location of form.

## Returns

`{array}` 

## Files

- [src/my-calendar-event-editor.php:3242](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L3242)
```php
apply_filters( 'mc_filter_event_controls', $controls, $mode, $event, $position = 'header' )
```



[← All Hooks](Hooks)
