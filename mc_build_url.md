## Auto-generated Example

```php
add_filter(
   'mc_build_url',
    function(
        $home,
        $add,
        $subtract,
        $root
    ) {
        // Your code here.
        return $home;
    },
    10,
    4
);
```

## Parameters

- `$home`
- `$add`
- `$subtract`
- `$root`

## Files

- [src/includes/urls.php:68](https://github.com/joedolson/my-calendar/blob/master/src/includes/urls.php#L68)
```php
apply_filters( 'mc_build_url', $home, $add, $subtract, $root )
```



[← All Hooks](Hooks)
