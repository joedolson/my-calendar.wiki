
Add custom capabilities to the array of My Calendar permissions. New capabilities can be assigned to roles in the My Calendar settings.

## Auto-generated Example

```php
add_filter(
   'mc_capabilities',
    function( array ) {
        // Your code here.
        return array;
    }
);
```

## Parameters

- `array` $caps Array of My Calendar capabilities in format ['capability' => 'Visible Label']. Other variable names: `$caps`

## Returns

`array` 

## Files

- [my-calendar-settings.php:373](https://github.com/joedolson/my-calendar/blob/master/my-calendar-settings.php#L373)
```php
apply_filters( 'mc_capabilities', $caps )
```



[← All Hooks](Hooks)
