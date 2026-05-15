
Filter the permission required to view admin links on frontend when using Pro. Default 'manage_options'.

## Auto-generated Example

```php
add_filter(
   'mcs_view_admin_links_on_frontend',
    function(
        {string} $permission,
        {object} $event
    ) {
        // Your code here.
        return $permission;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$permission` Permission required to see admin links instead of front-end links.
- *`{object}`* `$event` Current event.

## Returns

`{string}` 

## Files

- [src/my-calendar-output.php:1041](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-output.php#L1041)
```php
apply_filters( 'mcs_view_admin_links_on_frontend', 'manage_options', $event )
```



[← All Hooks](Hooks)
