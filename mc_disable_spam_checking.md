
Disable automatic spam checking (turned on when Akismet is active.)

## Auto-generated Example

```php
add_filter(
   'mc_disable_spam_checking',
    function(
        {bool} $disabled,
        {array} $post
    ) {
        // Your code here.
        return $disabled;
    },
    10,
    2
);
```

## Parameters

- *`{bool}`* `$disabled` True to disable spam checking. Default false.
- *`{array}`* `$post` Posted event details for checking.

## Returns

`{bool}` 

## Files

- [src/my-calendar-core.php:1675](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-core.php#L1675)
```php
apply_filters( 'mc_disable_spam_checking', false, $post )
```



[← All Hooks](Hooks)
