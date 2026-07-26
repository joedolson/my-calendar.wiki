
Runs right before a calendar event template is handled.

## Auto-generated Example

```php
add_action(
   'my_calendar_drawing_event',
    function( object $event ) {
        // Your code here.
    }
);
```

## Parameters

- *`object`* `$event` My Calendar Event Object.

## Files

- [my-calendar-output.php:223](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L223)
```php
do_action( 'my_calendar_drawing_event', $event )
```



[← All Hooks](Hooks)
