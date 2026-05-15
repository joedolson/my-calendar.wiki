
Filter the category key output in navigation.

## Auto-generated Example

```php
add_filter(
   'mc_category_key',
    function(
        {string} $key,
        {array} $categories
    ) {
        // Your code here.
        return $key;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$key` Key HTML output.
- *`{array}`* `$categories` Categories in key.

## Returns

`{string}` 

## Files

- [src/my-calendar-navigation.php:480](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-navigation.php#L480)
```php
apply_filters( 'mc_category_key', $key, $categories )
```



[← All Hooks](Hooks)
