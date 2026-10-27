
Filter to replace scripts used on front-end for list behavior. Default empty string.

## Auto-generated Example

```php
add_filter(
   'mc_list_js',
    function( string $url ) {
        // Your code here.
        return $url;
    }
);
```

## Parameters

- *`string`* `$url` URL to JS to operate My Calendar list view.

## Returns

`string` 

## Files

- [my-calendar-core.php:402](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L402)
```php
apply_filters( 'mc_list_js', '' )
```



[← All Hooks](Hooks)
