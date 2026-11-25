
Filter what sites are allowed CORS access.

## Auto-generated Example

```php
add_filter(
   'mc_setup_allowed_sites',
    function(
        array $allowed,
        string $origin
    ) {
        // Your code here.
        return $allowed;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$allowed` URLs permitted access. Default empty array.
- *`string`* `$origin` HTTP origin passed.

## Returns

`array` 

## Files

- [my-calendar-core.php:2569](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L2569)
```php
apply_filters( 'mc_setup_allowed_sites', array(), $origin )
```



[← All Hooks](Hooks)
