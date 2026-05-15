
Custom upcoming events date start value for upcoming events lists using date parameters.

## Auto-generated Example

```php
add_filter(
   'mc_upcoming_date_from',
    function(
        {string} $from,
        {array} $args
    ) {
        // Your code here.
        return $from;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$from` Starting date for this list of upcoming events in Y-m-d format.
- *`{array}`* `$args` Associative array holding the arguments used to generate this list of upcoming events.

## Returns

`{string}` List starting date.

## Files

- [src/my-calendar-widgets.php:112](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-widgets.php#L112)
```php
apply_filters( 'mc_upcoming_date_from', $args['from'], $args )
```



[← All Hooks](Hooks)
