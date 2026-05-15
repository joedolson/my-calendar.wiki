
Custom upcoming events date end value for upcoming events lists using date parameters.

## Auto-generated Example

```php
add_filter(
   'mc_upcoming_date_to',
    function(
        {string} $to,
        {array} $args
    ) {
        // Your code here.
        return $to;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$to` Ending date for this list of upcoming events in Y-m-d format.
- *`{array}`* `$args` Associative array holding the arguments used to generate this list of upcoming events.

## Returns

`{string}` List ending date.

## Files

- [src/my-calendar-widgets.php:123](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-widgets.php#L123)
```php
apply_filters( 'mc_upcoming_date_to', $args['to'], $args )
```



[← All Hooks](Hooks)
