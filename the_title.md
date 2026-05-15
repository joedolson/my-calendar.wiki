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

- [src/my-calendar-core.php:2329](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L2329)
```php
apply_filters( 'the_title', $event['title'], $event['post'] )
```

- [src/my-calendar-core.php:2360](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L2360)
```php
apply_filters( 'the_title', $event['title'], $event['post'] )
```



[← All Hooks](Hooks)
