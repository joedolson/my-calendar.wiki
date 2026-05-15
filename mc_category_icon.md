
Filter the HTML output for a category icon.

## Auto-generated Example

```php
add_filter(
   'mc_category_icon',
    function(
        {string} $image,
        {object} $event
    ) {
        // Your code here.
        return $image;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$image` Image HTML.
- *`{object}`* `$event` Event object.

## Returns

`{string}` 

## Files

- [src/my-calendar-categories.php:1545](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-categories.php#L1545)
```php
apply_filters( 'mc_category_icon', $image, $event_or_category )
```



[← All Hooks](Hooks)
