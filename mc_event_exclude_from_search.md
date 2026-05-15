
Should My Calendar post types be excluded from search. Default false.

Allowing the event post type to be searchable will not provide a true event search, especially with respect to recurring events.
It will not search recurring events by date, only the post content from each event. See https://github.com/joedolson/my-calendar/issues/23.

## Auto-generated Example

```php
add_filter(
   'mc_event_exclude_from_search',
    function( bool $show ) {
        // Your code here.
        return $show;
    }
);
```

## Parameters

- *`bool`* `$show` True to exclude from search.

## Files

- [src/includes/post-types.php:78](https://github.com/joedolson/my-calendar/blob/master/src/includes/post-types.php#L78)
```php
apply_filters( 'mc_event_exclude_from_search', true )
```



[← All Hooks](Hooks)
