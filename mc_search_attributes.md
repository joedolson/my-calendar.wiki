
Filter advanced search query arguments.

## Auto-generated Example

```php
add_filter(
   'mc_search_attributes',
    function(
        array $args,
        string $search
    ) {
        // Your code here.
        return $args;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$args` Search query arguments.
- *`string`* `$search` Search term.

## Returns

`array` 

## Files

- [my-calendar-events.php:633](https://github.com/joedolson/my-calendar/blob/master/my-calendar-events.php#L633)
```php
apply_filters( 'mc_search_attributes', $args, $search )
```



[← All Hooks](Hooks)
