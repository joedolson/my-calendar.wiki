
Filter to replace scripts used on front-end for mini calendar behavior. Default empty string.

## Auto-generated Example

```php
add_filter(
   'mc_mini_js',
    function( {string} $url ) {
        // Your code here.
        return $url;
    }
);
```

## Parameters

- *`{string}`* `$url` URL to JS to operate My Calendar mini calendar.

## Returns

`{string}` 

## Files

- [src/my-calendar-core.php:423](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L423)
```php
apply_filters( 'mc_mini_js', '' )
```



[← All Hooks](Hooks)
