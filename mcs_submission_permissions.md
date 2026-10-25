
Filter user capability required to use the My Calendar Pro front-end submissions.

## Auto-generated Example

```php
add_filter(
   'mcs_submission_permissions',
    function( string $capability ) {
        // Your code here.
        return $capability;
    }
);
```

## Parameters

- *`string`* `$capability` A string representing a WordPress capability.

## Returns

`string` A string representing a WordPress capability.

## Files

- [my-calendar.php:523](https://github.com/joedolson/my-calendar/blob/master/my-calendar.php#L523)
```php
apply_filters( 'mcs_submission_permissions', $capability )
```



[← All Hooks](Hooks)
