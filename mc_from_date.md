
Filter the calendar start date.

## Auto-generated Example

```php
add_filter(
   'mc_from_date',
    function(
        {string} $from,
        {string} $to,
        {array} $params
    ) {
        // Your code here.
        return $from;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$from` Start date of events shown in main calendar shortcode in format `yyyy-mm-dd`.
- *`{string}`* `$to` Ending date of current view in format `yyyy-mm-dd`.
- *`{array}`* `$params` Calendar view parameters.

## Returns

`{string}` 

## Files

- [src/includes/date-utilities.php:747](https://github.com/joedolson/my-calendar/blob/master/src/includes/date-utilities.php#L747)
```php
apply_filters( 'mc_from_date', $dates['from'], $dates['to'], $params )
```



[← All Hooks](Hooks)
