
Filter message returned to user after saving an event.

## Auto-generated Example

```php
add_filter(
   'mc_event_saved_message',
    function( {array} $saved_response ) {
        // Your code here.
        return $saved_response;
    }
);
```

## Parameters

- *`{array}`* `$saved_response` Array with event ID and message text.

## Returns

`{array}` 

## Files

- [src/my-calendar-event-editor.php:846](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L846)
```php
apply_filters( 'mc_event_saved_message', $saved_response )
```



[← All Hooks](Hooks)
