
Build the advanced search query. Default ''

## Auto-generated Example

```php
add_filter(
   'mc_advanced_search',
    function(
        {string} $search,
        {array|string} $query
    ) {
        // Your code here.
        return $search;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$search` Placeholder to create search results.
- *`{array|string}`* `$query` User search query parameters.

## Returns

`{array}` 

## Files

- [src/my-calendar-search.php:62](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-search.php#L62)
```php
apply_filters( 'mc_advanced_search', '', $query )
```



[← All Hooks](Hooks)
