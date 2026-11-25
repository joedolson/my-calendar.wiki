
Filter event notification email headers.

## Auto-generated Example

```php
add_filter(
   'mc_customize_email_headers',
    function(
        array $headers,
        object $event
    ) {
        // Your code here.
        return $headers;
    },
    10,
    2
);
```

## Parameters

- *`array`* `$headers` Email headers.
- *`object`* `$event` Event object.

## Returns

`string` 

## Files

- [my-calendar-core.php:1645](https://github.com/joedolson/my-calendar/blob/master/my-calendar-core.php#L1645)
```php
apply_filters( 'mc_customize_email_headers', $headers, $event )
```



[← All Hooks](Hooks)
