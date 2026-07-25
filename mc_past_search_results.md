
Filter number of past search results to return. Default 0.

## Auto-generated Example

```php
add_filter(
   'mc_past_search_results',
    function(
        int $before,
        string string = null
    ) {
        // Your code here.
        return $before;
    }
);
```

## Parameters

- *`int`* `$before` Number of results.
- *`string`* `string` $context 'advanced' for advanced search results. Other variable names: `string $context 'basic' for basic search results.`, `$basic`, `$advanced`

## Returns

`string` 

## Files

- [my-calendar-search.php:35](https://github.com/joedolson/my-calendar/blob/master/my-calendar-search.php#L35)
```php
apply_filters( 'mc_past_search_results', 0, 'basic' )
```

- [my-calendar-search.php:85](https://github.com/joedolson/my-calendar/blob/master/my-calendar-search.php#L85)
```php
apply_filters( 'mc_past_search_results', 0, 'advanced' )
```

- [my-calendar-events.php:568](https://github.com/joedolson/my-calendar/blob/master/my-calendar-events.php#L568)
```php
apply_filters( 'mc_past_search_results', 0 )
```



[← All Hooks](Hooks)
