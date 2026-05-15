
Filter link to event details in grid.

## Auto-generated Example

```php
add_filter(
   'mc_details_grid_link',
    function(
        {string} $more,
        {object} $event
    ) {
        // Your code here.
        return $more;
    },
    10,
    2
);
```

## Parameters

- *`{string}`* `$more` More link.
- *`{object}`* `$event` My Calendar event object.

## Files

- [src/my-calendar-templates.php:2317](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-templates.php#L2317)
```php
apply_filters( 'mc_details_grid_link', $more, $event )
```

- [src/templates/legacy-functions.php:176](https://github.com/joedolson/my-calendar/blob/master/src/templates/legacy-functions.php#L176)
```php
apply_filters( 'mc_details_grid_link', $more, $event )
```



[← All Hooks](Hooks)
