
Filter event notification email to header.

## Auto-generated Example

```php
add_filter(
   'mc_event_mail_to',
    function(
        string $to,
        array $details
    ) {
        // Your code here.
        return $to;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$to` Email to field string.
- *`array`* `$details` Array of details passed to email function.

## Returns

`string` 

## Files

- [my-calendar-core.php:1601](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L1601)
```php
apply_filters( 'mc_event_mail_to', mc_get_option( 'event_mail_to' ), $details )
```



[← All Hooks](Hooks)
