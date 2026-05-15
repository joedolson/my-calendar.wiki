
Filter the calendar end date.

## Auto-generated Example

```php
add_filter(
   'mc_to_date',
    function(
        {string} $to,
        {string} $from,
        {array} $params
    ) {
        // Your code here.
        return $to;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$to` End date of events shown in main calendar shortcode in format `yyyy-mm-dd`.
- *`{string}`* `$from` Starting date of current view in format `yyyy-mm-dd`.
- *`{array}`* `$params` Calendar view parameters.

## Returns

`{string}` 

## Files

- [src/includes/date-utilities.php:759](https://github.com/joedolson/my-calendar/blob/master/src/includes/date-utilities.php#L759)
```php
apply_filters( 'mc_to_date', $dates['to'], $dates['from'], $params )
```



[← All Hooks](Hooks)
