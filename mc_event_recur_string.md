
Text representation of a recurring event pattern.

## Auto-generated Example

```php
add_filter(
   'mc_event_recur_string',
    function(
        string $event_recur,
        object $event
    ) {
        // Your code here.
        return $event_recur;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$event_recur` Template HTML closing tag.
- *`object`* `$event` Event object.

## Returns

`string` 

## Files

- [my-calendar-templates.php:1942](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1942)
```php
apply_filters( 'mc_event_recur_string', $event_recur, $event )
```



[← All Hooks](Hooks)
