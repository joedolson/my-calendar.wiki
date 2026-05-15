
Filter primary category decision. Primary category is normally the alphabetically first listed category or the first selected private category.

## Auto-generated Example

```php
add_filter(
   'mc_set_primary_category',
    function(
        {int} $primary,
        {array} $cats,
        {array} $post
    ) {
        // Your code here.
        return $primary;
    },
    10,
    3
);
```

## Parameters

- *`{int}`* `$primary` Primary category ID.
- *`{array}`* `$cats` All selected categories.
- *`{array}`* `$post` Submitted query.

## Returns

`{int}` 

## Files

- [src/my-calendar-event-editor.php:2390](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L2390)
```php
apply_filters( 'mc_set_primary_category', $primary, $cats, $post )
```



[← All Hooks](Hooks)
