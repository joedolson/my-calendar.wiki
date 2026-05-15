
Add additional buttons to collection of settings tabs.

## Auto-generated Example

```php
add_filter(
   'mc_settings_section_links',
    function( {string} HTML ) {
        // Your code here.
        return HTML;
    }
);
```

## Parameters

- *`{string}`* `HTML` to output.

## Returns

`{string}` 

## Files

- [src/my-calendar-settings.php:727](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-settings.php#L727)
```php
apply_filters( 'mc_settings_section_links', '' )
```



[← All Hooks](Hooks)
