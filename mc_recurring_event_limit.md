
How many recurring events should there be before they are not shown? Default `50`.

## Auto-generated Example

```php
add_filter(
   'mc_recurring_event_limit',
    function( int $limit ) {
        // Your code here.
        return $limit;
    }
);
```

## Parameters

- *`int`* `$limit` Number of events where the large limit triggers.

## Returns

`int.` 

## Files

- [my-calendar-output.php:1480](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L1480)
```php
apply_filters( 'mc_recurring_event_limit', 50 )
```



[← All Hooks](Hooks)
