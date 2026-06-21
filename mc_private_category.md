
Filter the privacy status of an event.

## Auto-generated Example

```php
add_filter(
   'mc_private_category',
    function(
        bool $status,
        object $category
    ) {
        // Your code here.
        return $status;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `$status` true if a category is private, false if it is public.
- *`object`* `$category` A category object to test.

## Returns

`bool` 

## Files

- [includes/date-utilities.php:438](https://github.com/joedolson/my-calendar/blob/master/includes/date-utilities.php#L438)
```php
apply_filters( 'mc_private_category', $status, $category )
```



[← All Hooks](Hooks)
