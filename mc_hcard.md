
Filter location hcard HTML output.

## Auto-generated Example

```php
add_filter(
   'mc_hcard',
    function(
        {string} $hcard,
        {object} $event,
        {string},
        {string},
        {string}
    ) {
        // Your code here.
        return $hcard;
    },
    10,
    5
);
```

## Parameters

- *`{string}`* `$hcard` Formatted HTML output.
- *`{object}`* `$event` Event or location object.
- `{string}` $address 'true' to include the location address on the card. Other variable names: `$address`
- `{string}` $map 'true' to include the map link on the card. Other variable names: `$map`
- `{string}` $source 'event' or 'location'. Other variable names: `$source`

## Returns

`{string}` Formatted HTML hcard.

## Files

- [src/my-calendar-templates.php:537](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L537)
```php
apply_filters( 'mc_hcard', $hcard, $event, $address, $map, $source )
```



[← All Hooks](Hooks)
