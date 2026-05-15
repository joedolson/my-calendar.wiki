
Filter registration status of event. Default empty.

## Auto-generated Example

```php
add_filter(
   'mc_registration_state',
    function(
        {string} $status,
        {object} $event
    ) {
        // Your code here.
        return $status;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$status` String.
- *`{object}`* `$event` My Calendar event object.

## Returns

`{string}` 

## Files

- [src/templates/legacy-functions.php:245](https://github.com/joedolson/my-calendar/blob/master/src/templates/legacy-functions.php#L245)
```php
apply_filters( 'mc_registration_state', '', $event )
```



[← All Hooks](Hooks)
