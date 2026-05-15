
Runs right after a calendar event template is run.

## Auto-generated Example

```php
add_action(
   'my_calendar_event_drawn',
    function( {object} My ) {
        // Your code here.
    }
);
```

## Parameters

- *`{object}`* `My` Calendar event object.

## Files

- [src/my-calendar-output.php:319](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L319)
```php
do_action( 'my_calendar_event_drawn', $event )
```



[← All Hooks](Hooks)
