
How many recurring events should there be before they are not shown? Default `50`.

## Auto-generated Example

```php
add_filter(
   'mc_recurring_event_limit',
    function( {int} Number ) {
        // Your code here.
        return Number;
    }
);
```

## Parameters

- *`{int}`* `Number` of events where the large limit triggers.

## Returns

`{int}.` 

## Files

- [src/my-calendar-output.php:1507](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1507)
```php
apply_filters( 'mc_recurring_event_limit', 50 )
```



[← All Hooks](Hooks)
