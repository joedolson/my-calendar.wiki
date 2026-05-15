
Customize default image size for event output. Default is 'large' if it exists, 'medium' if not.

## Auto-generated Example

```php
add_filter(
   'mc_default_image_size',
    function( {string} $default_size ) {
        // Your code here.
        return $default_size;
    }
);
```

## Parameters

- *`{string}`* `$default_size` Image size designator.

## Returns

`{string}` Image size description key.

## Files

- [src/my-calendar-templates.php:1821](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L1821)
```php
apply_filters( 'mc_default_image_size', 'thumbnail' )
```

- [src/my-calendar-output.php:772](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L772)
```php
apply_filters( 'mc_default_image_size', $default_size )
```



[← All Hooks](Hooks)
