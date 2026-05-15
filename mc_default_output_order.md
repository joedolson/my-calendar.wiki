
Filter the order in which event template display elements are appended.

## Auto-generated Example

```php
add_filter(
   'mc_default_output_order',
    function(
        {array} $order,
        {object} $event
    ) {
        // Your code here.
        return $order;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$order` Array of ordered keywords representing items in template.
- *`{object}`* `$event` Event object.

## Returns

`{array}` 

## Files

- [src/templates/legacy-functions.php:313](https://github.com/joedolson/my-calendar/blob/master/src/templates/legacy-functions.php#L313)
```php
apply_filters( 'mc_default_output_order', $order, $event )
```



[← All Hooks](Hooks)
