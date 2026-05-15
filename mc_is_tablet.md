
Add custom logic to detect tablet environments for My Calendar.

## Auto-generated Example

```php
add_filter(
   'mc_is_tablet',
    function( bool $tablet ) {
        // Your code here.
        return $tablet;
    }
);
```

## Parameters

- *`bool`* `$tablet` true if mobile user agent detected. Default false.

## Returns

`bool` 

## Files

- [src/includes/conditionals.php:122](https://github.com/joedolson/my-calendar/blob/master/src/includes/conditionals.php#L122)
```php
apply_filters( 'mc_is_tablet', false )
```



[← All Hooks](Hooks)
