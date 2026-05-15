
Insert custom fields for categories.

## Auto-generated Example

```php
add_filter(
   'mc_category_fields',
    function(
        {string} $output,
        {object} $cur_cat
    ) {
        // Your code here.
        return $output;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$output` Field HTML output.
- *`{object}`* `$cur_cat` Current category object.

## Returns

`{string}` 

## Files

- [src/my-calendar-categories.php:558](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-categories.php#L558)
```php
apply_filters( 'mc_category_fields', '', $cur_cat )
```



[← All Hooks](Hooks)
