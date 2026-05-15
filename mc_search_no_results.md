
HTML template if no search results. Default `<li class='no-results'>" . __( 'Sorry, your search produced no results.', 'my-calendar' ) . '</li>`.

## Auto-generated Example

```php
add_filter(
   'mc_search_no_results',
    function(
        {string} $output,
        {string|array} $term
    ) {
        // Your code here.
        return $output;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$output` HTML output.
- *`{string|array}`* `$term` The search query arguments. Can be a string or an array of search parameters.

## Returns

`{string}` 

## Files

- [src/my-calendar-search.php:156](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-search.php#L156)
```php
apply_filters( 'mc_search_no_results', "<li class='no-results'>" . __( 'Sorry, your search produced no results.', 'my-calendar' ) . '</li>', $term )
```



[← All Hooks](Hooks)
