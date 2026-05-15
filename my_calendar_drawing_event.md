
Runs right before a calendar event template is handled.

## Auto-generated Example

```php
add_action(
   'my_calendar_drawing_event',
    function( {object} $event ) {
        // Your code here.
    }
);
```

## Parameters

- *`{object}`* `$event` My Calendar Event Object.

## Files

- [src/my-calendar-output.php:221](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L221)
```php
do_action( 'my_calendar_drawing_event', $event )
```



[← All Hooks](Hooks)
