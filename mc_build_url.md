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

- [includes/urls.php:65](https://github.com/joedolson/my-calendar/blob/master/includes/urls.php#L65)
```php
apply_filters( 'mc_build_url', $home, $add, $subtract, $root )
```



[← All Hooks](Hooks)
