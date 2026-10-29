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

- [includes/urls.php:79](https://github.com/joedolson/my-calendar/blob/master/includes/urls.php#L79)
```php
apply_filters( 'mc_use_embed_targets', false, $url )
```



[← All Hooks](Hooks)
