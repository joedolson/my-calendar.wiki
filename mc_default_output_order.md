
Filter the order in which event template display elements are appended.

## Auto-generated Example

```php
add_filter(
   'mc_default_output_order',
    function(
        array $order,
        object $event
    ) {
        // Your code here.
        return $order;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$order` Array of ordered keywords representing items in template.
- *`object`* `$event` Event object.

## Returns

`array` 

## Files

- [templates/legacy-functions.php:314](https://github.com/joedolson/my-calendar/blob/master/templates/legacy-functions.php#L314)
```php
apply_filters( 'mc_default_output_order', $order, $event )
```



[← All Hooks](Hooks)
