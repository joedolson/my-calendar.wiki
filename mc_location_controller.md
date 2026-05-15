
Filter the string of `<option>` elements inside the `<select>` input used for a controlled location field.

## Auto-generated Example

```php
add_filter(
   'mc_location_controller',
    function(
        {string} $option,
        {string} $fieldname,
        {string} $selected,
        {string} $context
    ) {
        // Your code here.
        return $option;
    },
    10,
    4
);
```

## Parameters

- *`{string}`* `$option` An HTML string of <option> elements to go inside the generated select field.
- *`{string}`* `$fieldname` The field being generated.
- *`{string}`* `$selected` The selected value for this location.
- *`{string}`* `$context` Whether this is being edited in a location or an event context.

## Files

- [src/my-calendar-locations.php:891](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-locations.php#L891)
```php
apply_filters( 'mc_location_controller', $options, $fieldname, $selected, $context )
```



[← All Hooks](Hooks)
