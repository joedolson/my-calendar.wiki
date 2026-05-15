
Filter arguments submitted to the API.

## Auto-generated Example

```php
add_filter(
   'mc_filter_api_args',
    function(
        {array},
        {array} $request
    ) {
        // Your code here.
        return {array};
    },
    10,
    2
);
```

## Parameters

- `{array}` $args Keys: ['from', 'to', 'category', 'ltype', 'lvalue', 'author', 'host', 'search']. Other variable names: `$args`
- *`{array}`* `$request` $_REQUEST parameters, sanitized.

## Returns

`{array}` 

## Files

- [src/my-calendar-api.php:83](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-api.php#L83)
```php
apply_filters( 'mc_filter_api_args', $args, $request )
```



[← All Hooks](Hooks)
