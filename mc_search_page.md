
Filter the target action URL for search query form. Should target a page with a [my_calendar} shortcode.

## Auto-generated Example

```php
add_filter(
   'mc_search_page',
    function( {string} $url ) {
        // Your code here.
        return $url;
    }
);
```

## Parameters

- *`{string}`* `$url` Target URL.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:2732](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L2732)
```php
apply_filters( 'mc_search_page', $url )
```



[← All Hooks](Hooks)
