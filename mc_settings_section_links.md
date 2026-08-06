
Add additional buttons to collection of settings tabs.

## Auto-generated Example

```php
add_filter(
   'mc_settings_section_links',
    function( string $links ) {
        // Your code here.
        return $links;
    }
);
```

## Parameters

- *`string`* `$links` HTML to output.

## Returns

`string` 

## Files

- [my-calendar-settings.php:744](https://github.com/joedolson/my-calendar/blob/master/my-calendar-settings.php#L744)
```php
apply_filters( 'mc_settings_section_links', '' )
```



[← All Hooks](Hooks)
