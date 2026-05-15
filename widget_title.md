## Auto-generated Example

```php
add_filter(
   'widget_title',
    function(
        $title,
        $instance,
        $args
    ) {
        // Your code here.
        return $title;
    },
    10,
    3
);
```

## Parameters

- `$title` Other variable names: `$my_calendar_mini_title`, `$widget_title`, `$today_title`
- `$instance`
- `$args`

## Files

- [src/includes/widgets/class-my-calendar-upcoming-widget.php:64](https://github.com/joedolson/my-calendar/blob/master/src/includes/widgets/class-my-calendar-upcoming-widget.php#L64)
```php
apply_filters( 'widget_title', $title, $instance, $args )
```

- [src/includes/widgets/class-my-calendar-simple-search.php:54](https://github.com/joedolson/my-calendar/blob/master/src/includes/widgets/class-my-calendar-simple-search.php#L54)
```php
apply_filters( 'widget_title', $instance['title'], $instance, $args )
```

- [src/includes/widgets/class-my-calendar-mini-widget.php:55](https://github.com/joedolson/my-calendar/blob/master/src/includes/widgets/class-my-calendar-mini-widget.php#L55)
```php
apply_filters( 'widget_title', $instance['my_calendar_mini_title'], $instance, $args )
```

- [src/includes/widgets/class-my-calendar-filters.php:54](https://github.com/joedolson/my-calendar/blob/master/src/includes/widgets/class-my-calendar-filters.php#L54)
```php
apply_filters( 'widget_title', $widget_title, $instance, $args )
```

- [src/includes/widgets/class-my-calendar-today-widget.php:58](https://github.com/joedolson/my-calendar/blob/master/src/includes/widgets/class-my-calendar-today-widget.php#L58)
```php
apply_filters( 'widget_title', $today_title, $instance, $args )
```



[← All Hooks](Hooks)
