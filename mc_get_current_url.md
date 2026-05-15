
Filter the URL returned for the current URL.

## Auto-generated Example

```php
add_filter(
   'mc_get_current_url',
    function( {string} $current_url ) {
        // Your code here.
        return $current_url;
    }
);
```

## Parameters

- *`{string}`* `$current_url` Current URL according to wp_rewrite.

## Returns

`{string}` 

## Files

- [src/my-calendar-core.php:1044](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L1044)
```php
apply_filters( 'mc_get_current_url', $current_url )
```



[← All Hooks](Hooks)
