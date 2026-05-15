
Filter the HTML output for single location details.

## Auto-generated Example

```php
add_filter(
   'mc_location_output',
    function(
        {string} $content,
        {object} $location
    ) {
        // Your code here.
        return $content;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$content` Full HTML output.
- *`{object}`* `$location` Calendar location object.

## Returns

`{string}` 

## Files

- [src/my-calendar-locations.php:1907](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-locations.php#L1907)
```php
apply_filters( 'mc_location_output', $content, $location )
```



[← All Hooks](Hooks)
