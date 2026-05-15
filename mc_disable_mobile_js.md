
Disable scripting on mobile devices.

## Auto-generated Example

```php
add_filter(
   'mc_disable_mobile_js',
    function( {bool} $disable ) {
        // Your code here.
        return $disable;
    }
);
```

## Parameters

- *`{bool}`* `$disable` Return true to disable JS on detected mobile devices.

## Returns

`{bool}` 

## Files

- [src/my-calendar-core.php:759](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L759)
```php
apply_filters( 'mc_disable_mobile_js', false )
```



[← All Hooks](Hooks)
