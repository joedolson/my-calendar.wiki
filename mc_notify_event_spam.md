
Action executed when an event is marked as spam and eemail notifications are enabled.

## Auto-generated Example

```php
add_action(
   'mc_notify_event_spam',
    function( object $event ) {
        // Your code here.
    }
);
```

## Parameters

- *`object`* `$event` Event object.

## Files

- [my-calendar-event-editor.php:724](https://github.com/joedolson/my-calendar/blob/master/my-calendar-event-editor.php#L724)
```php
do_action( 'mc_notify_event_spam', $event )
```



[← All Hooks](Hooks)
