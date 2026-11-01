
Filter the output HTML of the location selector.

## Auto-generated Example

```php
add_filter(
   'mc_location_selector',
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

- [my-calendar-navigation.php:1130](https://github.com/joedolson/my-calendar/blob/master/my-calendar-navigation.php#L1130)
```php
apply_filters( 'mc_location_selector', $output, $locations )
```



[← All Hooks](Hooks)
