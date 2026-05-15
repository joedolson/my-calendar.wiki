
Filter to replace scripts used on front-end for AJAX behavior. Default empty string.

## Auto-generated Example

```php
add_filter(
   'mc_ajax_js',
    function( {string} $url ) {
        // Your code here.
        return $url;
    }
);
```

## Parameters

- *`{string}`* `$url` URL to JS to operate My Calendar AJAX.

## Returns

`{string}` 

## Files

- [src/my-calendar-core.php:442](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L442)
```php
apply_filters( 'mc_ajax_js', '' )
```



[← All Hooks](Hooks)
