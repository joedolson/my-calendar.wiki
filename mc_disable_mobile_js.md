
Disable scripting on mobile devices.

## Auto-generated Example

```php
add_filter(
   'mc_disable_mobile_js',
    function( bool $disable ) {
        // Your code here.
        return $disable;
    }
);
```

## Parameters

- *`bool`* `$disable` Return true to disable JS on detected mobile devices.

## Returns

`bool` 

## Files

- [my-calendar-core.php:765](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L765)
```php
apply_filters( 'mc_disable_mobile_js', false )
```



[← All Hooks](Hooks)
