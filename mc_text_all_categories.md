
Filter text label for 'All Categories'.

## Auto-generated Example

```php
add_filter(
   'mc_text_all_categories',
    function( {string} $all ) {
        // Your code here.
        return $all;
    }
);
```

## Parameters

- *`{string}`* `$all` Text for link to show all categories.

## Returns

`{string}` 

## Files

- [src/my-calendar-navigation.php:460](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-navigation.php#L460)
```php
apply_filters( 'mc_text_all_categories', __( 'All Categories', 'my-calendar' ) )
```



[← All Hooks](Hooks)
