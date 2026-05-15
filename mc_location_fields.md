
Return custom fields for use in My Calendar locations. Fields should format like:

```$fields['location_type']   = array(
   'title'             => 'Location Type',
   'sanitize_callback' => 'sanitize_text_field',
   'display_callback'  => 'esc_html',
   'input_type'        => 'select',
   'input_values'      => array( 'Virtual', 'Private Home', 'Concert Hall', 'Outdoor Venue' ),
);```

## Auto-generated Example

```php
add_filter(
   'mc_location_fields',
    function( {array} Array ) {
        // Your code here.
        return Array;
    }
);
```

## Parameters

- *`{array}`* `Array` of custom fields.

## Returns

`{array}` 

## Files

- [src/my-calendar-locations.php:1135](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-locations.php#L1135)
```php
apply_filters( 'mc_location_fields', $fields )
```



[← All Hooks](Hooks)
