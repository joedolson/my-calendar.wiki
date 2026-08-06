
Filter the output HTML of the location list.

## Auto-generated Example

```php
add_filter(
   'mc_location_list',
    function(
        string $output,
        array $add
    ) {
        // Your code here.
        return $output;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$output` Output HTML for the form.
- *`array`* `$add` Array of locations represented in this list.

## Returns

`string` 

## Files

- [my-calendar-output.php:2970](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L2970)
```php
apply_filters( 'mc_location_list', $output, $locations )
```



[← All Hooks](Hooks)
