
Filter single event content prior to running shortcodes.

## Auto-generated Example

```php
add_filter(
   'mc_event_post_content',
    function(
        {string} $new_content,
        {string} $content,
        {WP_Post} $post
    ) {
        // Your code here.
        return $new_content;
    },
    10,
    3
);
```

## Parameters

- *`{string}`* `$new_content` Event content with event shortcode appended.
- *`{string}`* `$content` Original event content.
- *`{WP_Post}`* `$post` Post object.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:1459](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1459)
```php
apply_filters( 'mc_event_post_content', $new_content, $content, $post )
```



[← All Hooks](Hooks)
