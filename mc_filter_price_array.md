
Filter My Tickets pricing array for a single ticket.

## Auto-generated Example

```php
add_filter(
   'mc_filter_price_array',
    function(
        {array} $title_array,
        {int} $ticket_id
    ) {
        // Your code here.
        return $title_array;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$title_array` Pricing array for one Tribe ticket.
- *`{int}`* `$ticket_id` Tribe ticket ID.

## Returns

`{array}` 

## Files

- [src/includes/tribe.php:360](https://github.com/joedolson/my-calendar/blob/master/src/includes/tribe.php#L360)
```php
apply_filters( 'mc_filter_price_array', $title_array, $ticket_id )
```



[← All Hooks](Hooks)
