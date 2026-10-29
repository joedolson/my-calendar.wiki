
Add custom logic to detect mobile environments for My Calendar.

## Auto-generated Example

```php
add_filter(
   'mc_is_mobile',
    function( bool $mobile ) {
        // Your code here.
        return $mobile;
    }
);
```

## Parameters

- *`bool`* `$mobile` true if mobile user agent detected.

## Returns

`bool` 

## Files

- [includes/conditionals.php:102](https://github.com/joedolson/my-calendar/blob/master/includes/conditionals.php#L102)
```php
apply_filters( 'mc_is_mobile', $mobile )
```



[← All Hooks](Hooks)
