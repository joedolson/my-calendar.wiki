
Number of past results to show. Default `0`.

## Auto-generated Example

```php
add_filter(
   'mc_past_search_results',
    function(
        {int} $before,
        string {string} = null
    ) {
        // Your code here.
        return $before;
    }
);
```

## Parameters

- *`{int}`* `$before` Number of past results to display.
- *`string`* `{string}` $context 'advanced' for advanced search results. Other variable names: `{string} $context 'basic' for basic search results.`, `$basic`, `$advanced`

## Returns

`{int}` 

## Files

- [src/my-calendar-events.php:568](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-events.php#L568)
```php
apply_filters( 'mc_past_search_results', 0 )
```

- [src/my-calendar-search.php:35](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-search.php#L35)
```php
apply_filters( 'mc_past_search_results', 0, 'basic' )
```

- [src/my-calendar-search.php:85](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-search.php#L85)
```php
apply_filters( 'mc_past_search_results', 0, 'advanced' )
```



[← All Hooks](Hooks)
