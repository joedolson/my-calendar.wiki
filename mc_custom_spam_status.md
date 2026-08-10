
Test spam status before Akismet runs. Returns immediately and shortcircuits tests.

## Auto-generated Example

```php
add_filter(
   'mc_custom_spam_status',
    function(
        int $status,
        array $post
    ) {
        // Your code here.
        return $status;
    },
    10,
    2
);
```

## Parameters

- *`int`* `$status` Numeric status. 0 for valid, 1 for spam.
- *`array`* `$post` Submitted data from POST.

## Returns

`int` 

## Files

- [my-calendar-core.php:1692](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L1692)
```php
apply_filters( 'mc_custom_spam_status', 0, $post )
```



[← All Hooks](Hooks)
