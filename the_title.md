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

- [my-calendar-core.php:2347](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L2347)
```php
apply_filters( 'the_title', $event['title'], $event['post'] )
```

- [my-calendar-core.php:2380](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L2380)
```php
apply_filters( 'the_title', $event['title'], $event['post'] )
```



[← All Hooks](Hooks)
