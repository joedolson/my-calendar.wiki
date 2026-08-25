
Filter event notification email from header.

## Auto-generated Example

```php
add_filter(
   'mc_event_mail_from',
    function(
        string $from,
        array $details
    ) {
        // Your code here.
        return $from;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$from` Email string for email header from value.
- *`array`* `$details` Array of details passed to email function.

## Returns

`string` 

## Files

- [my-calendar-core.php:1592](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L1592)
```php
apply_filters( 'mc_event_mail_from', $from, $details )
```



[← All Hooks](Hooks)
