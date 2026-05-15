
Filter the HTML for the accessibility feature filter in navigation elements.

## Auto-generated Example

```php
add_filter(
   'mc_access_selector',
    function(
        {string} $output,
        {array} $access_options
    ) {
        // Your code here.
        return $output;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$output` HTML output for control.
- *`{array}`* `$access_options` Available accessibility options.

## Returns

`{string}` 

## Files

- [src/my-calendar-navigation.php:1020](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-navigation.php#L1020)
```php
apply_filters( 'mc_access_selector', $output, $access_options )
```



[← All Hooks](Hooks)
