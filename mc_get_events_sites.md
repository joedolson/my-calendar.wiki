
Filter site parameter in queries on a multisite network. Allows a query to show events merged from multiple sites using a single shortcode.

## Auto-generated Example

```php
add_filter(
   'mc_get_events_sites',
    function(
        {array} $site,
        {array} $args
    ) {
        // Your code here.
        return $site;
    },
    10,
    2
);
```

## Parameters

- *`{array}`* `$site` Array of sites or a single site if displaying events from a different site on the network.
- *`{array}`* `$args` Shortcode arguments.

## Returns

`{array}` 

## Files

- [src/my-calendar-events.php:257](https://github.com/joedolson/my-calendar/blob/master/src/my-calendar-events.php#L257)
```php
apply_filters( 'mc_get_events_sites', $site, $args )
```



[← All Hooks](Hooks)
