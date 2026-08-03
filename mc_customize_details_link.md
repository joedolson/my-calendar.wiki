
URL to an event's permalink page.

## Auto-generated Example

```php
add_filter(
   'mc_customize_details_link',
    function(
        string $permalink,
        object $event
    ) {
        // Your code here.
        return $permalink;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$permalink` Link to event details page/permalink.
- *`object`* `$event` Event object.

## Returns

`string` URL.

## Files

- [my-calendar-templates.php:1108](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L1108)
```php
apply_filters( 'mc_customize_details_link', $permalink, $event )
```



[← All Hooks](Hooks)
