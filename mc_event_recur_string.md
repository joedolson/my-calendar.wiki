
Text representation of a recurring event pattern.

## Auto-generated Example

```php
add_filter(
   'mc_event_recur_string',
    function(
        {string} $event_recur,
        {object} $event
    ) {
        // Your code here.
        return $event_recur;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$event_recur` Template HTML closing tag.
- *`{object}`* `$event` Event object.

## Returns

`{string}` 

## Files

- [src/my-calendar-templates.php:1915](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L1915)
```php
apply_filters( 'mc_event_recur_string', $event_recur, $event )
```



[← All Hooks](Hooks)
