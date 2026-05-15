
Filter that inserts search export links. Default empty string.

## Auto-generated Example

```php
add_filter(
   'mc_search_exportlinks',
    function(
        {string} $exports,
        {string} $output
    ) {
        // Your code here.
        return $exports;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$exports` String.
- *`{string}`* `$output` Search results.

## Returns

`{string}` 

## Files

- [src/my-calendar-search.php:144](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-search.php#L144)
```php
apply_filters( 'mc_search_exportlinks', '', $output )
```



[← All Hooks](Hooks)
