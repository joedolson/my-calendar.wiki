
Filter the default number of events to show per page in the event management screen.

## Auto-generated Example

```php
add_filter(
   'mc_num_per_page_default',
    function( int $items_per_page ) {
        // Your code here.
        return $items_per_page;
    }
);
```

## Parameters

- *`int`* `$items_per_page` The default number of events to show per page. Default is 50.

## Files

- [includes/screen-options.php:169](https://github.com/joedolson/my-calendar/blob/master/includes/screen-options.php#L169)
```php
apply_filters( 'mc_num_per_page_default', 50 )
```



[← All Hooks](Hooks)
