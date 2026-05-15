
Filter My Calendar view output. Returning any content will shortcircuit drawing event output.

## Auto-generated Example

```php
add_filter(
   'mc_custom_template',
    function(
        {string|bool} $details,
        {array} $tags,
        {object} $event,
        {string} $type,
        {string} $process_date,
        {string} $time,
        {string} $template
    ) {
        // Your code here.
        return $details;
    },
    10,
    7
);
```

## Parameters

- *`{string|bool}`* `$details` Output HTML for event. Default boolean false.
- *`{array}`* `$tags` Event data array passed to template function.
- *`{object}`* `$event` My Calendar event object.
- *`{string}`* `$type` View type.
- *`{string}`* `$process_date` Current date being processed.
- *`{string}`* `$time` View timeframe.
- *`{string}`* `$template` Existing template.

## Returns

`{string}` 

## Files

- [src/templates/legacy-functions.php:67](https://github.com/joedolson/my-calendar/blob/master/src/templates/legacy-functions.php#L67)
```php
apply_filters( 'mc_custom_template', false, $tags, $event, $type, $process_date, $time, $template )
```



[← All Hooks](Hooks)
