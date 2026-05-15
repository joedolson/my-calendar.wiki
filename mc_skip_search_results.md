
Number of results to skip. Default `0`. Used for pagination.

## Auto-generated Example

```php
add_filter(
   'mc_skip_search_results',
    function(
        {int} $after,
        string {string}
    ) {
        // Your code here.
        return $after;
    },
    10,
    2
);
```

## Parameters

- *`{int}`* `$after` Number of results to skip.
- *`string`* `{string}` $context 'advanced' for advanced search results. Other variable names: `$advanced`

## Returns

`{string}` 

## Files

- [src/my-calendar-search.php:74](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-search.php#L74)
```php
apply_filters( 'mc_skip_search_results', 0, 'advanced' )
```



[← All Hooks](Hooks)
