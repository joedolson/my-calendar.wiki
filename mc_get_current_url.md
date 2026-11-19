
Filter the URL returned for the current URL.

## Auto-generated Example

```php
add_filter(
   'mc_get_current_url',
    function( string $current_url ) {
        // Your code here.
        return $current_url;
    }
);
```

## Parameters

- *`string`* `$current_url` Current URL according to wp_rewrite.

## Returns

`string` 

## Files

- [my-calendar-core.php:1056](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L1056)
```php
apply_filters( 'mc_get_current_url', $current_url )
```



[← All Hooks](Hooks)
