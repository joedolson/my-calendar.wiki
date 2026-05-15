## Auto-generated Example

```php
add_filter(
   'mc_use_embed_targets',
    function(
        bool $false,
        string $url
    ) {
        // Your code here.
        return $false;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$false`
- *`string`* `$url`

## Files

- [src/includes/urls.php:82](https://github.com/joedolson/my-calendar/blob/master/src/includes/urls.php#L82)
```php
apply_filters( 'mc_use_embed_targets', false, $url )
```



[← All Hooks](Hooks)
