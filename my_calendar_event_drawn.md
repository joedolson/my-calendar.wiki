
Runs right after a calendar event template is run.

## Auto-generated Example

```php
add_action(
   'my_calendar_event_drawn',
    function( object $event ) {
        // Your code here.
    }
);
```

## Parameters

- *`object`* `$event` My Calendar event object.

## Files

- [my-calendar-output.php:316](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L316)
```php
do_action( 'my_calendar_event_drawn', $event )
```



[← All Hooks](Hooks)
