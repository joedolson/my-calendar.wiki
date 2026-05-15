
Filter whether event posts should automatically close comments. Default 'true'.

## Auto-generated Example

```php
add_filter(
   'mc_autoclose_comments',
    function(
        bool {bool},
        {WP_Post} $post
    ) {
        // Your code here.
        return {bool};
    },
    10,
    2
);
```

## Parameters

- *`bool`* `{bool}` $close 'true' to close comments. Other variable names: `$true`
- *`{WP_Post}`* `$post` Post object.

## Returns

`{bool}` 

## Files

- [src/includes/post-types.php:326](https://github.com/joedolson/my-calendar/blob/master/src/includes/post-types.php#L326)
```php
apply_filters( 'mc_autoclose_comments', true, $post )
```



[← All Hooks](Hooks)
