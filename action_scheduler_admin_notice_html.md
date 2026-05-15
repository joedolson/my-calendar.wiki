## Auto-generated Example

```php
add_filter(
   'action_scheduler_admin_notice_html',
    function(
        $action_message_html,
        $action,
        $notification
    ) {
        // Your code here.
        return $action_message_html;
    },
    10,
    3
);
```

## Parameters

- `$action_message_html`
- `$action`
- `$notification`

## Files

- [src/vendor/action-scheduler/classes/ActionScheduler_ListTable.php:440](https://github.com/joedolson/my-calendar/blob/master/src/vendor/action-scheduler/classes/ActionScheduler_ListTable.php#L440)
```php
apply_filters( 'action_scheduler_admin_notice_html', $action_message_html, $action, $notification )
```



[← All Hooks](Hooks)
