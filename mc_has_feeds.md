
Enable feeds for My Calendar post types.

## Auto-generated Example

```php
add_filter(
   'mc_has_feeds',
    function(
        {bool} $enabled,
        {string} $key
    ) {
        // Your code here.
        return $enabled;
    },
    10,
    2
);
```

## Parameters

- *`{bool}`* `$enabled` Default false.
- *`{string}`* `$key` Post type name.

## Returns

`{bool}` 

## Files

- [src/includes/post-types.php:269](https://github.com/joedolson/my-calendar/blob/master/src/includes/post-types.php#L269)
```php
apply_filters( 'mc_has_feeds', false, $key )
```



[← All Hooks](Hooks)
