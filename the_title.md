## Auto-generated Example

```php
add_filter(
   'the_title',
    function(
        $title,
        $post
    ) {
        // Your code here.
        return $title;
    },
    10,
    2
);
```

## Parameters

- `$title`
- `$post`

## Files

- [my-calendar-core.php:2333](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L2333)
```php
apply_filters( 'the_title', $event['title'], $event['post'] )
```

- [my-calendar-core.php:2366](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L2366)
```php
apply_filters( 'the_title', $event['title'], $event['post'] )
```



[← All Hooks](Hooks)
