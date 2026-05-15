
How many related events should there be before they are not shown? Default `50`.

## Auto-generated Example

```php
add_filter(
   'mc_related_event_limit',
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

- [src/my-calendar-output.php:1571](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1571)
```php
apply_filters( 'mc_related_event_limit', 50 )
```



[← All Hooks](Hooks)
