
HTML template before the search results. Default `<ol class="mc-event-list mc-search-results">`.

## Auto-generated Example

```php
add_filter(
   'mc_search_before',
    function(
        string $header,
        string|array $term,
        int $count
    ) {
        // Your code here.
        return $header;
    },
    10,
    3
);
```

## Parameters

- *`string`* `$header` HTML output.
- *`string|array`* `$term` The search query arguments. Can be a string or an array of search parameters.
- *`int`* `$count` Number of results.

## Files

- [src/my-calendar-search.php:168](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-search.php#L168)
```php
apply_filters( 'mc_search_before', '<h2>%s</h2><ol class="mc-event-list mc-search-results" role="list">', $term, $count )
```



[← All Hooks](Hooks)
