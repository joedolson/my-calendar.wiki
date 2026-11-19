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

- [my-calendar-core.php:2362](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L2362)
```php
apply_filters( 'the_title', $event['title'], $event['post'] )
```

- [my-calendar-core.php:2400](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L2400)
```php
apply_filters( 'the_title', $event['title'], $event['post'] )
```



[← All Hooks](Hooks)
