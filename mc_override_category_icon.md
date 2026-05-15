
Override the return value for a category icon.

## Auto-generated Example

```php
add_filter(
   'mc_override_category_icon',
    function(
        {bool} $override,
        {object} $event_or_category
    ) {
        // Your code here.
        return $override;
    },
    10,
    2
);
```

## Parameters

- *`{bool}`* `$override` Return a string value to short circuit the category icon query.
- *`{object}`* `$event_or_category` Event object.

## Returns

`{string|bool}` 

## Files

- [src/my-calendar-categories.php:1480](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-categories.php#L1480)
```php
apply_filters( 'mc_override_category_icon', false, $event_or_category )
```



[← All Hooks](Hooks)
