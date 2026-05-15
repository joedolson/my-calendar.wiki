
HTML template after the search results. Default `</ol>`.

## Auto-generated Example

```php
add_filter(
   'mc_search_after',
    function(
        {string} $footer,
        {string|array} $term
    ) {
        // Your code here.
        return $footer;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$footer` HTML output.
- *`{string|array}`* `$term` The search query arguments. Can be a string or an array of search parameters.

## Returns

`{string}` 

## Files

- [src/my-calendar-search.php:181](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-search.php#L181)
```php
apply_filters( 'mc_search_after', '</ol>', $term )
```



[← All Hooks](Hooks)
