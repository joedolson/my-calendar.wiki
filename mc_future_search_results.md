
Number of future results to show. Default `20`.

## Auto-generated Example

```php
add_filter(
   'mc_future_search_results',
    function(
        {int} $after,
        string {string} = null
    ) {
        // Your code here.
        return $after;
    }
);
```

## Parameters

- *`{int}`* `$after` Number of future results to display.
- *`string`* `{string}` $context 'advanced' for advanced search results. Other variable names: `{string} $context 'basic' for basic search results.`, `$basic`, `$advanced`

## Returns

`{int}` 

## Files

- [src/my-calendar-events.php:578](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-events.php#L578)
```php
apply_filters( 'mc_future_search_results', 15 )
```

- [src/my-calendar-search.php:46](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-search.php#L46)
```php
apply_filters( 'mc_future_search_results', 20, 'basic' )
```

- [src/my-calendar-search.php:96](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-search.php#L96)
```php
apply_filters( 'mc_future_search_results', 20, 'advanced' )
```



[← All Hooks](Hooks)
