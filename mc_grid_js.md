
Filter to replace scripts used on front-end for grid behavior. Default empty string.

## Auto-generated Example

```php
add_filter(
   'mc_grid_js',
    function( {string} $url ) {
        // Your code here.
        return $url;
    }
);
```

## Parameters

- *`{string}`* `$url` URL to JS to operate My Calendar grid view.

## Returns

`{string}` 

## Files

- [src/my-calendar-core.php:387](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L387)
```php
apply_filters( 'mc_grid_js', '' )
```



[← All Hooks](Hooks)
