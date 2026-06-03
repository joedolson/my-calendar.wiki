
Filter the default values for My Calendar settings.

## Auto-generated Example

```php
add_filter(
   'mc_default_options',
    function( array $options ) {
        // Your code here.
        return $options;
    }
);
```

## Parameters

- *`array`* `$options` Array of My Calendar settings.

## Returns

`array` 

## Files

- [my-calendar-install.php:450](https://github.com/joedolson/my-calendar/blob/master/my-calendar-install.php#L450)
```php
apply_filters( 'mc_default_options', $options )
```



[← All Hooks](Hooks)
