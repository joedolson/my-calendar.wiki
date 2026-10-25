
Filter whether event posts should automatically close comments. Default 'true'.

## Auto-generated Example

```php
add_filter(
   'mc_autoclose_comments',
    function(
        bool bool,
        WP_Post $post
    ) {
        // Your code here.
        return bool;
    },
    10,
    2
);
```

## Parameters

- *`bool`* `bool` $close 'true' to close comments. Other variable names: `$true`
- *`WP_Post`* `$post` Post object.

## Returns

`bool` 

## Files

- [includes/post-types.php:360](https://github.com/joedolson/my-calendar/blob/master/includes/post-types.php#L360)
```php
apply_filters( 'mc_autoclose_comments', true, $post )
```



[← All Hooks](Hooks)
