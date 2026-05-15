
Default map height. Default value `300px`.

## Auto-generated Example

```php
add_filter(
   'mc_map_height',
    function(
        {string} $height,
        {object} $event
    ) {
        // Your code here.
        return $height;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$height` Height parameter passed to map container style attribute.
- *`{object}`* `$event` Event or location object containing location information.

## Returns

`{string}` Value.

## Files

- [src/my-calendar-templates.php:1395](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L1395)
```php
apply_filters( 'mc_map_height', '300px', $event )
```



[← All Hooks](Hooks)
