
Filter default event length. Events without a specified end time are considered to occupy one hour by default.

## Auto-generated Example

```php
add_filter(
   'mc_default_event_length',
    function( string $string_default_modifier_event_length_in_a_human-language_string_interpretable_by_strtotime_default_hour ) {
        // Your code here.
        return $string_default_modifier_event_length_in_a_human-language_string_interpretable_by_strtotime_default_hour;
    }
);
```

## Parameters

- *`string`* `$string_default_modifier_event_length_in_a_human-language_string_interpretable_by_strtotime_default_hour` Other variable names: `$1_hour`

## Returns

`{string}` 

## Files

- [src/my-calendar-event-editor.php:2314](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-event-editor.php#L2314)
```php
apply_filters( 'mc_default_event_length', '1 hour' )
```



[← All Hooks](Hooks)
