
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

- [includes/conditionals.php:125](https://github.com/joedolson/my-calendar/blob/master/includes/conditionals.php#L125)
```php
apply_filters( 'mc_is_tablet', false )
```



[← All Hooks](Hooks)
