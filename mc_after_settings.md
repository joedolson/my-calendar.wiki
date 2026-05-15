
Render content after settings panels have displayed. Default ''.

## Auto-generated Example

```php
add_filter(
   'mc_after_settings',
    function( {string} $after_settings ) {
        // Your code here.
        return $after_settings;
    }
);
```

## Parameters

- *`{string}`* `$after_settings` Output content.

## Returns

`{string}` 

## Files

- [src/my-calendar-settings.php:2177](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-settings.php#L2177)
```php
apply_filters( 'mc_after_settings', '' )
```



[← All Hooks](Hooks)
