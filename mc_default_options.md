
Filter the default values for My Calendar settings.

## Auto-generated Example

```php
add_filter(
   'mc_default_options',
    function( {array} $options ) {
        // Your code here.
        return $options;
    }
);
```

## Parameters

- *`{array}`* `$options` Array of My Calendar settings.

## Returns

`{array}` 

## Files

- [src/my-calendar-install.php:455](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-install.php#L455)
```php
apply_filters( 'mc_default_options', $options )
```



[← All Hooks](Hooks)
