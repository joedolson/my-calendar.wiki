
Format a single title for display in single titles on list view.

## Auto-generated Example

```php
add_filter(
   'mc_list_title_title',
    function(
        string $title,
        object $now
    ) {
        // Your code here.
        return $title;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$title` Event title.
- *`object`* `$now` Event object.

## Returns

`string` 

## Files

- [my-calendar-output.php:1134](https://github.com/joedolson/my-calendar/blob/master/my-calendar-output.php#L1134)
```php
apply_filters( 'mc_list_title_title', strip_tags( wp_unslash( $now->event_title ), mc_strip_tags() ), $now )
```



[← All Hooks](Hooks)
