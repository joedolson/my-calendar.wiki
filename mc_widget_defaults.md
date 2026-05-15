
Customize the default values used for Upcoming and Today's events widgets.

## Auto-generated Example

```php
add_filter(
   'mc_widget_defaults',
    function( {array} ) {
        // Your code here.
        return {array};
    }
);
```

## Parameters

- `{array}` $defaults Array of values used to set up upcoming and today's events lists in widgets. Other variable names: `$defaults`

## Returns

`{array}` 

## Files

- [src/my-calendar-install.php:58](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-install.php#L58)
```php
apply_filters( 'mc_widget_defaults', $defaults )
```



[← All Hooks](Hooks)
