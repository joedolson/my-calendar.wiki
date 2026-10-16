
Filter link to event details in grid.

## Auto-generated Example

```php
add_filter(
   'mc_details_grid_link',
    function(
        string $more,
        object $event
    ) {
        // Your code here.
        return $more;
    },
    10,
    2
);
```

## Parameters

- *`string`* `$more` More link.
- *`object`* `$event` My Calendar event object.

## Returns

`string` 

## Files

- [templates/legacy-functions.php:177](https://github.com/joedolson/my-calendar/blob/master/templates/legacy-functions.php#L177)
```php
apply_filters( 'mc_details_grid_link', $more, $event )
```

- [my-calendar-templates.php:2349](https://github.com/joedolson/my-calendar/blob/master/my-calendar-templates.php#L2349)
```php
apply_filters( 'mc_details_grid_link', $more, $event )
```



[← All Hooks](Hooks)
