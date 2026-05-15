
## ActionMigrator.php

- [`action_scheduler/migrate_action_failed`](action_scheduler/migrate_action_failed)
- [`action_scheduler/migrate_action_incomplete`](action_scheduler/migrate_action_incomplete)
- [`action_scheduler/migrated_action`](action_scheduler/migrated_action)
- [`action_scheduler/no_action_to_migrate`](action_scheduler/no_action_to_migrate)

## ActionScheduler.php

- [`action_scheduler_init`](action_scheduler_init) Fires when Action Scheduler is ready: it is safe to use the procedural API after this point.
- [`action_scheduler_load_deprecated_functions`](action_scheduler_load_deprecated_functions) Fires when Action Scheduler is ready: it is safe to use the procedural API after this point.
- [`action_scheduler_pre_init`](action_scheduler_pre_init) Fires in the early stages of Action Scheduler init hook.

## ActionScheduler_Abstract_QueueRunner.php

- [`action_scheduler_after_execute`](action_scheduler_after_execute)
- [`action_scheduler_before_execute`](action_scheduler_before_execute)
- [`action_scheduler_begin_execute`](action_scheduler_begin_execute)
- [`action_scheduler_execution_ignored`](action_scheduler_execution_ignored)
- [`action_scheduler_failed_execution`](action_scheduler_failed_execution) Runs when action execution fails.
- [`action_scheduler_failed_to_schedule_next_instance`](action_scheduler_failed_to_schedule_next_instance)
- [`action_scheduler_failed_validation`](action_scheduler_failed_validation) Runs when action validation fails.
- [`action_scheduler_maximum_execution_time_likely_to_be_exceeded`](action_scheduler_maximum_execution_time_likely_to_be_exceeded)
- [`action_scheduler_memory_exceeded`](action_scheduler_memory_exceeded)
- [`action_scheduler_queue_runner_concurrent_batches`](action_scheduler_queue_runner_concurrent_batches)
- [`action_scheduler_queue_runner_time_limit`](action_scheduler_queue_runner_time_limit)
- [`action_scheduler_recurring_action_failure_threshold`](action_scheduler_recurring_action_failure_threshold) Controls the failure threshold for recurring actions.
- [`action_scheduler_recurring_action_is_consistently_failing`](action_scheduler_recurring_action_is_consistently_failing) If a recurring action is assessed as consistently failing, it will not be rescheduled. This hook provides a
- [`action_scheduler_use_cpu_execution_time`](action_scheduler_use_cpu_execution_time)

## ActionScheduler_Abstract_QueueRunner_Deprecated.php

- [`action_scheduler_maximum_execution_time`](action_scheduler_maximum_execution_time)

## ActionScheduler_Abstract_Schema.php

- [`action_scheduler/created_table`](action_scheduler/created_table)
- [`action_scheduler_before_schema_update`](action_scheduler_before_schema_update) Allow custom processing before updating a table schema.

## ActionScheduler_ActionFactory.php

- [`action_scheduler_stored_action_class`](action_scheduler_stored_action_class)
- [`action_scheduler_stored_action_instance`](action_scheduler_stored_action_instance) Allow 3rd party code to change the instantiated action for a given hook, args, schedule and group.

## ActionScheduler_AdminView.php

- [`action_scheduler_admin_view_class`](action_scheduler_admin_view_class)
- [`action_scheduler_check_pastdue_actions`](action_scheduler_check_pastdue_actions)
- [`action_scheduler_pastdue_actions_check`](action_scheduler_pastdue_actions_check)
- [`action_scheduler_pastdue_actions_check_interval`](action_scheduler_pastdue_actions_check_interval)
- [`action_scheduler_pastdue_actions_check_pre`](action_scheduler_pastdue_actions_check_pre)
- [`action_scheduler_pastdue_actions_extra_notices`](action_scheduler_pastdue_actions_extra_notices)
- [`action_scheduler_pastdue_actions_min`](action_scheduler_pastdue_actions_min)
- [`action_scheduler_pastdue_actions_seconds`](action_scheduler_pastdue_actions_seconds)

## ActionScheduler_AsyncRequest_QueueRunner.php

- [`action_scheduler_allow_async_request_runner`](action_scheduler_allow_async_request_runner)
- [`action_scheduler_async_request_sleep_seconds`](action_scheduler_async_request_sleep_seconds)
- [`action_scheduler_run_queue`](action_scheduler_run_queue)

## ActionScheduler_Compatibility.php

- [`admin_memory_limit`](admin_memory_limit)

## ActionScheduler_DBStore.php

- [`action_scheduler_bulk_cancel_actions`](action_scheduler_bulk_cancel_actions)
- [`action_scheduler_claim_actions_order_by`](action_scheduler_claim_actions_order_by) Sets the order-by clause used in the action claim query.
- [`action_scheduler_db_supports_skip_locked`](action_scheduler_db_supports_skip_locked) Filter whether the database supports the SKIP LOCKED modifier for queries.

## ActionScheduler_DataController.php

- [`action_scheduler_migration_dependencies_met`](action_scheduler_migration_dependencies_met)

## ActionScheduler_FatalErrorMonitor.php

- [`action_scheduler_unexpected_shutdown`](action_scheduler_unexpected_shutdown)

## ActionScheduler_ListTable.php

- [`action_scheduler_admin_notice_html`](action_scheduler_admin_notice_html)
- [`action_scheduler_enable_recreate_data_store`](action_scheduler_enable_recreate_data_store)
- [`action_scheduler_list_table_column_args`](action_scheduler_list_table_column_args)

## ActionScheduler_Lock.php

- [`action_scheduler_lock_class`](action_scheduler_lock_class)
- [`action_scheduler_lock_duration`](action_scheduler_lock_duration)

## ActionScheduler_Logger.php

- [`action_scheduler_logger_class`](action_scheduler_logger_class)

## ActionScheduler_QueueCleaner.php

- [`action_scheduler_cleanup_batch_size`](action_scheduler_cleanup_batch_size) Filter the batch size when cleaning the queue.
- [`action_scheduler_default_cleaner_statuses`](action_scheduler_default_cleaner_statuses) Filter the statuses when cleaning the queue.
- [`action_scheduler_failed_action`](action_scheduler_failed_action)
- [`action_scheduler_failure_period`](action_scheduler_failure_period)
- [`action_scheduler_reset_action`](action_scheduler_reset_action)
- [`action_scheduler_retention_period`](action_scheduler_retention_period) Filter the minimum scheduled date age for action deletion.
- [`action_scheduler_timeout_period`](action_scheduler_timeout_period)

## ActionScheduler_QueueRunner.php

- [`action_scheduler_after_process_queue`](action_scheduler_after_process_queue)
- [`action_scheduler_before_process_queue`](action_scheduler_before_process_queue)
- [`action_scheduler_queue_runner_batch_size`](action_scheduler_queue_runner_batch_size)
- [`action_scheduler_queue_runner_class`](action_scheduler_queue_runner_class)
- [`action_scheduler_queue_runner_flush_cache`](action_scheduler_queue_runner_flush_cache) When an external object cache is in use, and when wp_cache_flush_runtime() is not available, then
- [`action_scheduler_run_schedule`](action_scheduler_run_schedule)

## ActionScheduler_RecurringActionScheduler.php

- [`action_scheduler_ensure_recurring_actions`](action_scheduler_ensure_recurring_actions) Fires to allow extensions to verify and ensure their recurring actions are scheduled.

## ActionScheduler_Store.php

- [`action_scheduler_extra_action_counts`](action_scheduler_extra_action_counts) Allows 3rd party code to add extra action counts (used in filters in the list table).
- [`action_scheduler_store_class`](action_scheduler_store_class)

## ActionScheduler_wpPostStore.php

- [`action_scheduler_canceled_action`](action_scheduler_canceled_action)
- [`action_scheduler_completed_action`](action_scheduler_completed_action) Fires after a scheduled action has been completed.
- [`action_scheduler_deleted_action`](action_scheduler_deleted_action)
- [`action_scheduler_failed_fetch_action`](action_scheduler_failed_fetch_action)
- [`action_scheduler_maximum_args_length`](action_scheduler_maximum_args_length)
- [`action_scheduler_stored_action`](action_scheduler_stored_action)

## ActionScheduler_wpPostStore_PostStatusRegistrar.php

- [`action_scheduler_post_status_args`](action_scheduler_post_status_args)
- [`action_scheduler_post_status_failed_labels`](action_scheduler_post_status_failed_labels)
- [`action_scheduler_post_status_running_labels`](action_scheduler_post_status_running_labels)

## ActionScheduler_wpPostStore_PostTypeRegistrar.php

- [`action_scheduler_post_type_args`](action_scheduler_post_type_args)

## ActionScheduler_wpPostStore_TaxonomyRegistrar.php

- [`action_scheduler_taxonomy_args`](action_scheduler_taxonomy_args)

## Controller.php

- [`action_scheduler/migration_config`](action_scheduler/migration_config)
- [`action_scheduler_migrate_data_store`](action_scheduler_migrate_data_store)

## DryRun_ActionMigrator.php

- [`action_scheduler/migrate_action_dry_run`](action_scheduler/migrate_action_dry_run)

## ProgressBar.php

- [`action_scheduler/progress_tick`](action_scheduler/progress_tick)

## Runner.php

- [`action_scheduler/migration_batch_complete`](action_scheduler/migration_batch_complete)
- [`action_scheduler/migration_batch_starting`](action_scheduler/migration_batch_starting)

## Scheduler.php

- [`action_scheduler/migration_batch_size`](action_scheduler/migration_batch_size)
- [`action_scheduler/migration_complete`](action_scheduler/migration_complete)
- [`action_scheduler/migration_interval`](action_scheduler/migration_interval)

## WP_Async_Request.php

- [`_post_args`](_post_args) Filters the post arguments used during an async request.
- [`_query_args`](_query_args) Filters the post arguments used during an async request.
- [`_query_url`](_query_url) Filters the post arguments used during an async request.
- [`https_local_ssl_verify`](https_local_ssl_verify)

## action-scheduler.php

- [`action_scheduler_pre_theme_init`](action_scheduler_pre_theme_init)

## category-icons.php

- [`mc_get_core_icon_index`](mc_get_core_icon_index) Filter the index of icons available to My Calendar categories.
- [`mc_get_core_icons`](mc_get_core_icons) Filter the array of icons available to My Calendar categories.

## class-gamajo-template-loader.php

- [`_get_template_part`](_get_template_part) Allow template choices to be filtered.
- [`_get_template_part_{$slug}`](_get_template_part_{$slug})
- [`_template_paths`](_template_paths) Allow ordered list of template paths to be amended.
- [`get_template_part_{$slug}`](get_template_part_{$slug})

## class-my-calendar-upcoming-widget.php

- [`widget_title`](widget_title)

## conditionals.php

- [`mc_is_mobile`](mc_is_mobile) Add custom logic to detect mobile environments for My Calendar.
- [`mc_is_tablet`](mc_is_tablet) Add custom logic to detect tablet environments for My Calendar.
- [`mc_output_is_visible`](mc_output_is_visible) Filter whether any given piece of information should be output.
- [`mc_user_can_see_private_events`](mc_user_can_see_private_events) Filter whether an event is visible to the current user.
- [`mc_user_can_see_this_event`](mc_user_can_see_this_event) Filter whether a personal event is visible.

## date-utilities.php

- [`mc_event_future`](mc_event_future) Execute action before an event will occur.
- [`mc_event_happening`](mc_event_happening) Execute action while an event is happening.
- [`mc_event_over`](mc_event_over) Execute action after an event has occurred.
- [`mc_from_date`](mc_from_date) Filter the calendar start date.
- [`mc_get_week_days`](mc_get_week_days) Filter the days of the week as used for column headings in grid format.
- [`mc_hide_additional_days`](mc_hide_additional_days) Hide subsequent days of events crossing multiple days.
- [`mc_ordinal`](mc_ordinal)
- [`mc_private_event`](mc_private_event) Filter the privacy status of an event or category.
- [`mc_to_date`](mc_to_date) Filter the calendar end date.

## db.php

- [`mc_db_prefix`](mc_db_prefix) Filter the database prefix. Useful when accessing a remote database with a different prefix.

## deprecated.php

- [`mc_event_access_choices`](mc_event_access_choices) Filter available event accessibility options.
- [`mc_location_access_choices`](mc_location_access_choices) Filter choices available for location accessibility services.

## event-utilities.php

- [`mc_event_states`](mc_event_states) Filter available event status types.
- [`mc_event_states_by_type`](mc_event_states_by_type) Filter the display type for event states.
- [`mc_event_states_label`](mc_event_states_label) Filter the label for an event state.
- [`mc_event_states_type`](mc_event_states_type) Filter the display conditions of an event status.

## functions.php

- [`pre_as_enqueue_async_action`](pre_as_enqueue_async_action) Provides an opportunity to short-circuit the default process for enqueuing async
- [`pre_as_schedule_cron_action`](pre_as_schedule_cron_action) Provides an opportunity to short-circuit the default process for enqueuing cron
- [`pre_as_schedule_recurring_action`](pre_as_schedule_recurring_action) Provides an opportunity to short-circuit the default process for enqueuing recurring
- [`pre_as_schedule_single_action`](pre_as_schedule_single_action) Provides an opportunity to short-circuit the default process for enqueuing single

## general-utilities.php

- [`mc_custom_user_select`](mc_custom_user_select) Filter the list of users used to select authors or hosts.
- [`mc_debug`](mc_debug) Execute a custom debug action during an mc_debug call. Runs if MC_DEBUG_METHOD is not 'email'.
- [`mc_event_link_expires`](mc_event_link_expires)
- [`mc_filter_user_arguments`](mc_filter_user_arguments) Filter WP_User_Query arguments in `mc_get_users()`.
- [`mc_filter_{$type}`](mc_filter_{$type}) Filter My Calendar admin notices.
- [`mc_get_users`](mc_get_users) Bypass mc_get_users return value when getting users in My Calendar.
- [`mc_no_fifth_week`](mc_no_fifth_week)
- [`mc_skip_holidays`](mc_skip_holidays)
- [`mc_strip_tags`](mc_strip_tags)

## ical.php

- [`mc_event_has_alarm`](mc_event_has_alarm) Filter information used to set an alarm on an event in .ics files.
- [`mc_ical_timezone`](mc_ical_timezone) Filter TimeZone passed to `DateTimeZone` to set event timezone in iCal.
- [`mc_ical_x_published_ttl`](mc_ical_x_published_ttl) Filter the suggested frequency for iCal subscription sources to be rechecked. Default 1440 (One day in minutes).

## kses.php

- [`mc_kses_post`](mc_kses_post)

## legacy-functions.php

- [`mc_custom_template`](mc_custom_template) Filter My Calendar view output. Returning any content will shortcircuit drawing event output.
- [`mc_default_output_order`](mc_default_output_order) Filter the order in which event template display elements are appended.
- [`mc_draw_upcoming_event`](mc_draw_upcoming_event) Draw a custom template for upcoming events. Returning any non-empty string short circuits other template settings.
- [`mc_event_content`](mc_event_content) Filter details output.
- [`mc_event_detail_`](mc_event_detail_) Filter individual display output items. Variable filter name based on `array( 'close', 'inner_title', 'list_title', 'time_html', 'img', 'description', 'short', 'location', 'access', 'link', 'status', 'tickets', 'author', 'host', 'sharing', 'return' );`
- [`mc_event_upcoming`](mc_event_upcoming) Filter upcoming events list item output.
- [`mc_event_upcoming_after`](mc_event_upcoming_after) Closing elements for today's events list items. Default `</li>`.
- [`mc_event_upcoming_before`](mc_event_upcoming_before) Opening elements for today's events list items. Default `<li class="$classes">`.
- [`mc_heading_level_list`](mc_heading_level_list) Filter list event heading level. Default 'h3'.
- [`mc_registration_state`](mc_registration_state) Filter registration status of event. Default empty.
- [`mc_use_custom_template`](mc_use_custom_template) Filter My Calendar view template.

## my-calendar-access-terms.php

- [`mc_post_access_term_form`](mc_post_access_term_form) Execute action after access term editor form prints to screen.

## my-calendar-api.php

- [`mc_api_auto_date`](mc_api_auto_date) Default date for API 'to' parameter. Default '+ 7 days'.
- [`mc_api_key`](mc_api_key) Filter to test access to the event API. Default 'true'.
- [`mc_filter_api_args`](mc_filter_api_args) Filter arguments submitted to the API.
- [`mc_ical_attributes`](mc_ical_attributes) Filter calendar arguments for iCal output.
- [`mc_ical_download_from`](mc_ical_download_from) Filter iCal download 'from' date.
- [`mc_ical_download_to`](mc_ical_download_to) Filter iCal download 'to' date.

## my-calendar-categories.php

- [`mc_category_fields`](mc_category_fields) Insert custom fields for categories.
- [`mc_category_icon`](mc_category_icon) Filter the HTML output for a category icon.
- [`mc_category_list`](mc_category_list) Filter the categories available in a category selection interface.
- [`mc_override_category_icon`](mc_override_category_icon) Override the return value for a category icon.
- [`mc_post_add_category`](mc_post_add_category) Execute action after inserting a new category into the My Calendar database.
- [`mc_post_category_form`](mc_post_category_form) Execute action after category editor form prints to screen.
- [`mc_pre_add_category`](mc_pre_add_category) Filter data before inserting a new category.
- [`mc_private_categories`](mc_private_categories) Filter which categories are considered private.
- [`mc_save_user`](mc_save_user) Execute action when saving My Calendar data in a user profile.
- [`mc_user_fields`](mc_user_fields) Add custom fields to the My Calendar section of the user profile.

## my-calendar-core.php

- [`mc_add_events_url`](mc_add_events_url) Filter URL displayed for 'Add Event' link in adminbar. Return empty value to disable.
- [`mc_adminbar_uri`](mc_adminbar_uri) Filter URL displayed for 'My Calendar' link in adminbar.
- [`mc_ajax_js`](mc_ajax_js) Filter to replace scripts used on front-end for AJAX behavior. Default empty string.
- [`mc_convert_locations_select_to_autocomplete`](mc_convert_locations_select_to_autocomplete) Filter the number of locations required to trigger a switch between a select input and an autocomplete.
- [`mc_custom_dirs`](mc_custom_dirs) Filter My Calendar's array of directories to check for custom files. Use to define where your custom templates and styles will be found.
- [`mc_custom_spam_status`](mc_custom_spam_status) Test spam status before Akismet runs. Returns immediately and shortcircuits tests.
- [`mc_customize_email_headers`](mc_customize_email_headers) Filter event notification email headers.
- [`mc_disable_mobile_js`](mc_disable_mobile_js) Disable scripting on mobile devices.
- [`mc_disable_spam_checking`](mc_disable_spam_checking) Disable automatic spam checking (turned on when Akismet is active.)
- [`mc_display_css_on_archives`](mc_display_css_on_archives) Filter whether My Calendar styles should be displayed on archive pages. Default 'true'.
- [`mc_event_mail_bcc`](mc_event_mail_bcc) Filter event notification email bcc headers.
- [`mc_event_mail_body`](mc_event_mail_body) Filter event notification email body.
- [`mc_event_mail_from`](mc_event_mail_from) Filter event notification email from header.
- [`mc_event_mail_subject`](mc_event_mail_subject) Filter event notification email subject.
- [`mc_event_mail_to`](mc_event_mail_to) Filter event notification email to header.
- [`mc_file_exists`](mc_file_exists) Filter test for whether a file exists. Return true to confirm file exists.
- [`mc_get_current_url`](mc_get_current_url) Filter the URL returned for the current URL.
- [`mc_get_file`](mc_get_file) Filter file paths for My Calendar files.
- [`mc_grid_js`](mc_grid_js) Filter to replace scripts used on front-end for grid behavior. Default empty string.
- [`mc_list_js`](mc_list_js) Filter to replace scripts used on front-end for list behavior. Default empty string.
- [`mc_mini_js`](mc_mini_js) Filter to replace scripts used on front-end for mini calendar behavior. Default empty string.
- [`mc_registered_stylesheet`](mc_registered_stylesheet) Filter url to get My Calendar stylesheet.
- [`mc_send_notification`](mc_send_notification) Filter whether email notifications should be sent.
- [`mc_setup_allowed_sites`](mc_setup_allowed_sites) Filter what sites are allowed CORS access.
- [`mc_style_variables`](mc_style_variables) Filter the core My Calendar CSS variables.
- [`the_title`](the_title)

## my-calendar-design.php

- [`mc_select_preset_templates`](mc_select_preset_templates) Filter the selectable list of template options in settings.

## my-calendar-event-editor.php

- [`mc_before_delete_event`](mc_before_delete_event) Action run just before an event is deleted.
- [`mc_before_event_form`](mc_before_event_form) Insert content before the event form. Not in the form.
- [`mc_before_save_insert`](mc_before_save_insert) Filter updated event data prior to saving.
- [`mc_before_save_update`](mc_before_save_update) Filter updated event data prior to saving.
- [`mc_cached_pages_to_refresh`](mc_cached_pages_to_refresh) Filter URLS that should be refreshed in caches.
- [`mc_custom_content_editor`](mc_custom_content_editor) Filter the editor to use a custom content editor field.
- [`mc_datepicker_html`](mc_datepicker_html) Filter the My Calendar datepicker output.
- [`mc_datetime_inputs`](mc_datetime_inputs) Filter My Calendar default date/time inputs.
- [`mc_default_event_length`](mc_default_event_length) Filter default event length. Events without a specified end time are considered to occupy one hour by default.
- [`mc_delete_event`](mc_delete_event) Action run when an event is deleted.
- [`mc_delete_event_instance`](mc_delete_event_instance) Action run when a single date of an event is deleted.
- [`mc_deleted_post`](mc_deleted_post) Execute action when an event's post is deleted.
- [`mc_event_access_fields`](mc_event_access_fields) Custom fields after event accessibility selections.
- [`mc_event_details`](mc_event_details) Render custom fields in the admin.
- [`mc_event_notices`](mc_event_notices) Filter notices. This is really handled and used as an action, but is still labeled a filter for backwards compatibility.
- [`mc_event_permalink_slug`](mc_event_permalink_slug) Filter the permalink slug for My Calendar events. Return value will be run through `sanitize_title()`.
- [`mc_event_registration_form`](mc_event_registration_form) Filter event registration form for event input.
- [`mc_event_saved_message`](mc_event_saved_message) Filter message returned to user after saving an event.
- [`mc_fields_required`](mc_fields_required) Generate errors for required fields.
- [`mc_filter_event_controls`](mc_filter_event_controls) Filter array of controls shown on event editor.
- [`mc_insert_custom_fields`](mc_insert_custom_fields) Container for custom fields inserted after the event title field.
- [`mc_insert_recurring`](mc_insert_recurring) Short circuit inserting a recurring event. Return true if event should not be inserted.
- [`mc_instance_data`](mc_instance_data) Filter recurring event instance data array.
- [`mc_instance_format`](mc_instance_format) Filter recurring event instance database format array.
- [`mc_notify_event_spam`](mc_notify_event_spam) Action executed when an event is marked as spam and eemail notifications are enabled.
- [`mc_post_template`](mc_post_template) Filter post template when event post is generated.
- [`mc_pre_checkdata`](mc_pre_checkdata) Filter posted data before performing event data checks.
- [`mc_save_event`](mc_save_event) Run action when an event is saved.
- [`mc_set_primary_category`](mc_set_primary_category) Filter primary category decision. Primary category is normally the alphabetically first listed category or the first selected private category.
- [`mc_show_block`](mc_show_block) Filter the content of an editing block.
- [`mc_time_max`](mc_time_max) Set the latest time an event can be scheduled for.
- [`mc_time_min`](mc_time_min) Set the earliest time an event can be scheduled for.
- [`mc_transition_event`](mc_transition_event) Execute an action when an event changes status.
- [`mc_twitter_text`](mc_twitter_text)
- [`mc_update_event_post`](mc_update_event_post) Execute action when an event's post is updated.
- [`mcs_check_conflicts`](mcs_check_conflicts) Filter the results of a check for time/location conflicts.

## my-calendar-event-manager.php

- [`mc_api_can_edit_event`](mc_api_can_edit_event) Filter permissions to edit an event via the My Calendar Pro REST API.
- [`mc_bulk_actions`](mc_bulk_actions) Filter Event manager bulk actions.
- [`mc_can_edit_event`](mc_can_edit_event) Filter permissions to edit an event.
- [`mc_do_bulk_actions`](mc_do_bulk_actions) Execute custom bulk actions.
- [`mc_filter_admin_grid_args`](mc_filter_admin_grid_args) Filter arguments used to display the calendar grid view for admins.
- [`mc_mass_{$action}`](mc_mass_{$action}) Dynamic action executed when a group of events is bulk modified.
- [`mc_user_permissions`](mc_user_permissions) Filter permissions for users editing a category.
- [`mcs_complete_submission`](mcs_complete_submission) Run action when a publically submitted event is un-spammed.

## my-calendar-events.php

- [`mc_event_object`](mc_event_object) Customize the My Calendar event object.
- [`mc_filter_events`](mc_filter_events) Filter events returned by mc_get_all_events queries. Function returns a range of events based on proximity to the current date using parameters for number of days/events before or after today.
- [`mc_filter_offset`](mc_filter_offset) Filter timezone offset applied when displaying events. Can fix issues with an incorrect server time.
- [`mc_future_search_results`](mc_future_search_results) Number of future results to show. Default `20`.
- [`mc_get_events_sites`](mc_get_events_sites) Filter site parameter in queries on a multisite network. Allows a query to show events merged from multiple sites using a single shortcode.
- [`mc_happening_next_template`](mc_happening_next_template) Customize the template used to draw the next event shortcode output.
- [`mc_happening_now_template`](mc_happening_now_template) Customize the template used to draw the "happening now" shortcode output.
- [`mc_past_search_results`](mc_past_search_results) Number of past results to show. Default `0`.
- [`mc_primary_sort`](mc_primary_sort) Set primary sort for getting happening events. Default 'occur_begin'.
- [`mc_rss_feed_date_range`](mc_rss_feed_date_range) Filter how many days of newly added events will be included in ICS subscription links.
- [`mc_search_attributes`](mc_search_attributes) Filter advanced search query arguments.
- [`mc_searched_events`](mc_searched_events) Filter search events.
- [`mc_secondary_sort`](mc_secondary_sort) Set secondary sort for getting happening events. Default 'event_title ASC'.
- [`my_calendar_events_args`](my_calendar_events_args) Filter calendar event query arguments.

## my-calendar-generator.php

- [`mc_generator_tab_content`](mc_generator_tab_content) Insert a tab panel into the shortcode generator tabs.
- [`mc_generator_tabs`](mc_generator_tabs) Insert a tab selector button into the shortcode generator tab list.
- [`mc_shortcode_generator`](mc_shortcode_generator) Inject custom shortcode generator output. Handles custom shortcode generation.

## my-calendar-group-manager.php

- [`mc_event_registration`](mc_event_registration) Filter event registration fields.
- [`mc_groups_pre_checkdata`](mc_groups_pre_checkdata) Filter posted event group data prior to running event data checks.
- [`mc_save_grouped_events`](mc_save_grouped_events) Run action when a group of events are saved.
- [`mc_update_group_data`](mc_update_group_data) Filter calendar update data before saving an individual event when managing groups.

## my-calendar-help.php

- [`mc_after_help`](mc_after_help) Execute action after My Calendar Help data.
- [`mc_before_help`](mc_before_help) Execute action after My Calendar Help data.

## my-calendar-install.php

- [`mc_default_options`](mc_default_options) Filter the default values for My Calendar settings.
- [`mc_widget_defaults`](mc_widget_defaults) Customize the default values used for Upcoming and Today's events widgets.

## my-calendar-limits.php

- [`mc_location_limit_sql`](mc_location_limit_sql) Customize location limit SQL.
- [`mc_search_fields`](mc_search_fields) Customize admin search MATCH columns when db is MyISAM.

## my-calendar-location-manager.php

- [`mc_clean_duplicate_locations`](mc_clean_duplicate_locations) Run when action to clean up duplicate locations is run.
- [`mc_location_manager_cells`](mc_location_manager_cells) Add custom column table cells to Location Manager.
- [`mc_location_manager_headers`](mc_location_manager_headers) Add custom column table headers to Location Manager.
- [`mc_mass_delete_locations`](mc_mass_delete_locations) Run when multiple locations are deleted.

## my-calendar-locations.php

- [`mc_controlled_field`](mc_controlled_field) Filter whether a controllable location field has controlled values.
- [`mc_countries_filters`](mc_countries_filters) Filter the country list before returning.
- [`mc_create_location_post`](mc_create_location_post) Executed an action when a location post is created.
- [`mc_delete_location`](mc_delete_location) Executed an action when a location is deleted.
- [`mc_delete_location_posts`](mc_delete_location_posts) Executed an action when a location's post is deleted.
- [`mc_display_location_events`](mc_display_location_events) Filter the arguments used to generate upcoming events for a location. Default ['ltype' => 'name', 'lvalue' => {location_label}, 'type' => 'events', 'after' => 5, 'before' => 0, 'fallback' => 'No events currently scheduled at this location.'].
- [`mc_filter_location_results`](mc_filter_location_results) Filter returned results when searching locations.
- [`mc_location_container_primary`](mc_location_container_primary) Append content in the primary column of location fields.
- [`mc_location_container_secondary`](mc_location_container_secondary) Append content in the secondary column of location fields.
- [`mc_location_controller`](mc_location_controller) Filter the string of `<option>` elements inside the `<select>` input used for a controlled location field.
- [`mc_location_fields`](mc_location_fields) Return custom fields for use in My Calendar locations. Fields should format like:
- [`mc_location_output`](mc_location_output) Filter the HTML output for single location details.
- [`mc_modify_location`](mc_modify_location) Executed an action when a location is modified.
- [`mc_order_location_fields`](mc_order_location_fields) Filter available custom fields & set display order.
- [`mc_save_location`](mc_save_location) Execute an action when a location is saved.
- [`mc_update_location_post`](mc_update_location_post) Executed an action when a location post is updated.

## my-calendar-migrate.php

- [`mc_handle_importer_custom_fields`](mc_handle_importer_custom_fields) Handle custom fields passed from the importer before doing the import.
- [`mc_importer_custom_fields`](mc_importer_custom_fields) Output any custom fields or data required by the importer.

## my-calendar-navigation.php

- [`mc_access_selector`](mc_access_selector) Filter the HTML for the accessibility feature filter in navigation elements.
- [`mc_category_key`](mc_category_key) Filter the category key output in navigation.
- [`mc_category_key_array`](mc_category_key_array) Filter the array of categories used to generate the category legend in My Calendar.
- [`mc_category_selector`](mc_category_selector) Filter the HTML for the category filter dropdown in navigation elements.
- [`mc_footer_navigation`](mc_footer_navigation) Filter the order in which navigation elements are shown at the bottom of the calendar.
- [`mc_format_toggle_html`](mc_format_toggle_html) Filter the HTML for the list/grid/card format switcher in navigation elements.
- [`mc_header_navigation`](mc_header_navigation) Filter the order in which navigation elements are shown on the top of the calendar.
- [`mc_jumpbox`](mc_jumpbox) Filter the HTML for the date jumpbox controls.
- [`mc_month_format`](mc_month_format) Filter the date format used for previous link if the previous link is in the same year.
- [`mc_month_year_format`](mc_month_year_format) Filter the date format used for previous link if the prev link is in a different year.
- [`mc_next_link`](mc_next_link) Filter HTML output for navigation 'next' link.
- [`mc_previous_link`](mc_previous_link) Filter HTML output for navigation 'prev' link.
- [`mc_text_all_categories`](mc_text_all_categories) Filter text label for 'All Categories'.
- [`mc_time_toggle_html`](mc_time_toggle_html) Filter the HTML for the time format switcher in navigation elements.
- [`mc_today_link`](mc_today_link) Filter HTML output for navigation 'today' link.

## my-calendar-output.php

- [`mc_after_calendar`](mc_after_calendar) Append content after the calendar.
- [`mc_after_event`](mc_after_event) Append content after single event. Default empty string.
- [`mc_after_event_no_details`](mc_after_event_no_details) Filter container after event details when view details panel is disabled.
- [`mc_all_list_dates`](mc_all_list_dates) Change whether list format removes dates with no events.
- [`mc_before_calendar`](mc_before_calendar) Prepend content before the calendar.
- [`mc_before_event`](mc_before_event) Prepend content before single event. Default empty string.
- [`mc_before_event_no_details`](mc_before_event_no_details) Filter container before event details when view details panel is disabled.
- [`mc_body_classes`](mc_body_classes) Filter classes used on the main My Calendar wrapper element.
- [`mc_calendar_attributes`](mc_calendar_attributes) Filter calendar view attributes.
- [`mc_close_button`](mc_close_button) Filter event modal close button label.
- [`mc_disable_link`](mc_disable_link) Display details links globally from main calendar view.
- [`mc_display_format`](mc_display_format) Filter the display format.
- [`mc_event_classes`](mc_event_classes) Filter event classes.
- [`mc_event_details_output`](mc_event_details_output) Filter event details HTML. Content not including title header.
- [`mc_event_image_alt`](mc_event_image_alt) Customize alt attribute for an event featured image that is not attached to a post.
- [`mc_event_post_content`](mc_event_post_content) Filter single event content prior to running shortcodes.
- [`mc_event_title`](mc_event_title) Customize event title in group views.
- [`mc_execute_the_content`](mc_execute_the_content) Enable running `the_content` filters on My Calendar output.
- [`mc_filter_day`](mc_filter_day) Filter the starting day for the [my_calendar] shortcode.
- [`mc_filter_location_list`](mc_filter_location_list) Filter the `where` clause of the location list SQL query. Default empty string.
- [`mc_filter_month`](mc_filter_month) Filter the starting month for the [my_calendar] shortcode.
- [`mc_filter_year`](mc_filter_year) Filter the starting year for the [my_calendar] shortcode.
- [`mc_grid_date`](mc_grid_date) Alter the date format used to show the current day in grid view. Default 'j'.
- [`mc_grid_day_wrapper`](mc_grid_day_wrapper) Alter the date wrapper HTML element for the grid view. Default `td`.
- [`mc_grid_header_wrapper`](mc_grid_header_wrapper) Alter the HTML date header element for the grid view. Default `th`
- [`mc_grid_week_wrapper`](mc_grid_week_wrapper) Change the element wrapping a week of events in grid view. Default `tr`.
- [`mc_grid_wrapper`](mc_grid_wrapper) Alter the outer wrapper HTML element for the grid view. Default `table`.
- [`mc_grouped_events`](mc_grouped_events) For large lists of related events, related events are not shown by default. Only runs if number of related events higher than `mc_related_event_limit`.
- [`mc_heading`](mc_heading) Filter the main calendar heading in multiday views.
- [`mc_heading_inner_title`](mc_heading_inner_title) Filter event title inside event heading.
- [`mc_heading_level`](mc_heading_level) Main heading level. Default `h2`.
- [`mc_heading_level_table`](mc_heading_level_table) Filter default event heading when in a table.
- [`mc_hide_nextmonth`](mc_hide_nextmonth) Hide events in next or previous month in grid view.
- [`mc_hide_past_dates`](mc_hide_past_dates) Filter whether past dates are hidden in the initial list view. Dates are only hidden when no date parameters are set in the URL.
- [`mc_legacy_templates_enabled`](mc_legacy_templates_enabled) Filter legacy templates status. New templates are intended for release with version 3.5.0 and will be in alpha at least through then.
- [`mc_list_event_title_hint`](mc_list_event_title_hint) Format a single title for display in multiple titles on list view.
- [`mc_list_title_title`](mc_list_title_title) Format a single title for display in single titles on list view.
- [`mc_list_titles_separator`](mc_list_titles_separator) Filter separator used to separate a collection of event titles on the list view day while collapsed.
- [`mc_location_list`](mc_location_list) Filter the output HTML of the location list.
- [`mc_location_selector`](mc_location_selector) Filter the output HTML of the location selector.
- [`mc_override_featured_image`](mc_override_featured_image) Fires when displaying an event image in the default template. Return false to show the template image rather than the theme's featured image.
- [`mc_process_shortcodes`](mc_process_shortcodes) Disable shortcode parsing in content. Default 'true'.
- [`mc_recurring_event_limit`](mc_recurring_event_limit) How many recurring events should there be before they are not shown? Default `50`.
- [`mc_recurring_events`](mc_recurring_events) For large lists of recurring events, recurring events are not shown by default.
- [`mc_related_event_limit`](mc_related_event_limit) How many related events should there be before they are not shown? Default `50`.
- [`mc_search_page`](mc_search_page) Filter the target action URL for search query form. Should target a page with a [my_calendar} shortcode.
- [`mc_show_months`](mc_show_months) Filter how many months to show in list views.
- [`mc_show_week_number`](mc_show_week_number) Should the number of the week (1-52) appear in the calendar grid.
- [`mc_single_event_shortcode`](mc_single_event_shortcode) Filter shortcode before appending to single event content.
- [`mc_single_event_title`](mc_single_event_title) Customize event title in single view.
- [`mc_time_html_values`](mc_time_html_values) Filter time and date display values.
- [`mc_titles_format`](mc_titles_format) Format titles displayed in multiple titles on list view. Default ''. Returning any value will shortcircuit standard formatting.
- [`mcs_time_block`](mcs_time_block) Filter time block output.
- [`mcs_view_admin_links_on_frontend`](mcs_view_admin_links_on_frontend) Filter the permission required to view admin links on frontend when using Pro. Default 'manage_options'.
- [`my_calendar_body`](my_calendar_body) Filter the calendar shortcode main body output.
- [`my_calendar_drawing_event`](my_calendar_drawing_event) Runs right before a calendar event template is handled.
- [`my_calendar_event_drawn`](my_calendar_event_drawn) Runs right after a calendar event template is run.
- [`the_content`](the_content)

## my-calendar-print.php

- [`mc_print_return_url`](mc_print_return_url) Filter the root URL used to generate the return URL.
- [`mc_print_view_head`](mc_print_view_head) Execute action in the `head` element of the My Calendar print view, where wp_head() won't be run.
- [`mc_return_to_calendar`](mc_return_to_calendar) Return to calendar URL from print view.

## my-calendar-search.php

- [`mc_advanced_search`](mc_advanced_search) Build the advanced search query. Default ''
- [`mc_search_after`](mc_search_after) HTML template after the search results. Default `</ol>`.
- [`mc_search_before`](mc_search_before) HTML template before the search results. Default `<ol class="mc-event-list mc-search-results">`.
- [`mc_search_exportlinks`](mc_search_exportlinks) Filter that inserts search export links. Default empty string.
- [`mc_search_no_results`](mc_search_no_results) HTML template if no search results. Default `<li class='no-results'>" . __( 'Sorry, your search produced no results.', 'my-calendar' ) . '</li>`.
- [`mc_search_template`](mc_search_template) Template for outputting search results. Default `<strong>{date}</strong> {title} {details}`.
- [`mc_skip_search_results`](mc_skip_search_results) Number of results to skip. Default `0`. Used for pagination.

## my-calendar-settings.php

- [`mc_after_settings`](mc_after_settings) Render content after settings panels have displayed. Default ''.
- [`mc_capabilities`](mc_capabilities) Add custom capabilities to the array of My Calendar permissions. New capabilities can be assigned to roles in the My Calendar settings.
- [`mc_save_settings`](mc_save_settings) Run when settings are saved. Default ''.
- [`mc_settings_section_links`](mc_settings_section_links) Add additional buttons to collection of settings tabs.

## my-calendar-shortcodes.php

- [`mc_display_author`](mc_display_author) Filter the author parameter for a My Calendar view if set as 'current'. Default current user ID.
- [`mc_display_host`](mc_display_host) Filter the host parameter for a My Calendar view if set as 'current'. Default current user ID.
- [`mc_jumpbox_future_years`](mc_jumpbox_future_years) How many years into the future should be shown in the navigation jumpbox. Default '5'.

## my-calendar-templates.php

- [`mc_create_tags`](mc_create_tags) Execute action before tags are created.
- [`mc_customize_details_link`](mc_customize_details_link) URL to an event's permalink page.
- [`mc_date_badge`](mc_date_badge) Filter the date badge HTML.
- [`mc_date_format`](mc_date_format) Filter date format in main calendar view.
- [`mc_date_utc_format`](mc_date_utc_format) End date format used in 'date_end_utc'. Default from My Calendar settings.
- [`mc_daterange_begin_format`](mc_daterange_begin_format) Start date format used in 'date' and 'daterange' template tags. Fallback value for `datespan`. Default from My Calendar settings.
- [`mc_daterange_end_format`](mc_daterange_end_format) End date format used in 'enddate' and 'daterange' template tags. Default from My Calendar settings.
- [`mc_default_image_size`](mc_default_image_size) Customize default image size for event output. Default is 'large' if it exists, 'medium' if not.
- [`mc_details_grid_link`](mc_details_grid_link) Filter link to event details in grid.
- [`mc_details_template`](mc_details_template) Filter template for the `{details}` output. Default: `Details about {title}`.
- [`mc_event_expired`](mc_event_expired) Execute action once an event is over.
- [`mc_event_expired_link`](mc_event_expired_link) Link to return if an event's link has expired. Default empty string.
- [`mc_event_recur_string`](mc_event_recur_string) Text representation of a recurring event pattern.
- [`mc_event_schema`](mc_event_schema) Filter JSON/LD event schema data. https://schema.org/event.
- [`mc_excerpt_length`](mc_excerpt_length) Length of My Calendar generated excerpts in words. Default 55.
- [`mc_filter_image_data`](mc_filter_image_data) Filter template tag array and add image data. Runs before other template tags are created. Use `mc_filter_shortcodes` to modify existing template tags.
- [`mc_filter_shortcodes`](mc_filter_shortcodes) Filter all template tags after generation.
- [`mc_gcal_description`](mc_gcal_description) Filter `details` parameter added to Google Calendar link. Default `&details=$description`. Return value needs to be URL encoded.
- [`mc_gcal_location`](mc_gcal_location) Filter `location` parameter added to Google Calendar link. Default `&location=$location`. Return value needs to be URL encoded.
- [`mc_get_uri`](mc_get_uri) Link to the My Calendar main calendar view.
- [`mc_gmap_html`](mc_gmap_html) Source HTML for generating a map of calendar locations.
- [`mc_hcard`](mc_hcard) Filter location hcard HTML output.
- [`mc_inner_content`](mc_inner_content) Filter event content inside wrapper.
- [`mc_inner_content_template_fields`](mc_inner_content_template_fields) Filter fields that `mc_inner_content` runs on in templates.
- [`mc_insert_author_data`](mc_insert_author_data) Filter template tag array and add author data. Runs before other template tags are created. Use `mc_filter_shortcodes` to modify existing template tags.
- [`mc_location_events_link`](mc_location_events_link) Filter link to location-specific events in hcard.
- [`mc_location_schema`](mc_location_schema) Filter array used to generate location schema. See https://schema.org/location.
- [`mc_map_height`](mc_map_height) Default map height. Default value `300px`.
- [`mc_map_html`](mc_map_html) Source HTML for a single location marker.
- [`mc_map_icon`](mc_map_icon) URL to Google Map marker image.
- [`mc_map_label`](mc_map_label) Label for link to Maps for event location.
- [`mc_map_url`](mc_map_url) Google maps URL.
- [`mc_map_width`](mc_map_width) Default map width. Default value `100%`.
- [`mc_notime_label`](mc_notime_label) Label to use in place of time for an event with no fixed time.
- [`mc_phone_format`](mc_phone_format) Format a phone number for display in template tags.
- [`mc_post_thumbnail_atts`](mc_post_thumbnail_atts) Customize featured image attributes.
- [`mc_preset_template`](mc_preset_template) Filter the HTML output of default list presets.
- [`mc_recurring_template`](mc_recurring_template) HTML format for displaying recurring events on a single event view. Default `{date}, {time}`.
- [`mc_related_template`](mc_related_template) HTML format for displaying related events on a single event view. Default `{date}, {time}`.
- [`mc_return_uri`](mc_return_uri) Filter URL appended on single event view to return to calendar.
- [`mc_subheading_level`](mc_subheading_level) Filter subheading levels inside event content.
- [`mc_tags_created`](mc_tags_created) Execute action when tags are created.
- [`mc_template`](mc_template) Filter a rendered My Calendar template after parsing.
- [`mc_use_avatars`](mc_use_avatars) Filter to enable or disable avatars.
- [`mc_use_permalinks`](mc_use_permalinks) Check whether permalinks are enabled.

## my-calendar-widgets.php

- [`mc_draw_todays_event`](mc_draw_todays_event) Draw a custom template for today's events. Returning any non-empty string short circuits other template settings.
- [`mc_event_today`](mc_event_today) Filter the array of events listed in today's events lists.
- [`mc_include_today_in_total`](mc_include_today_in_total) Should today's events be counted towards total number of upcoming events. Default `yes`. Any value other than 'no' will be interpreted as 'yes'.
- [`mc_today_attributes`](mc_today_attributes) Modify the arguments used to generate today's events.
- [`mc_todays_events_after`](mc_todays_events_after) Closing elements for today's events list items. Default `</li>`.
- [`mc_todays_events_before`](mc_todays_events_before) Modify the HTML preceding each list item in a list of today's events.
- [`mc_todays_events_footer`](mc_todays_events_footer) Replace the list footer for today's events lists. Default value `</ul>`.
- [`mc_todays_events_header`](mc_todays_events_header) Replace the list header for today's events lists. Default value `<ul id='todays-events-$hash' class='mc-event-list todays-events'$lang>`.
- [`mc_upcoming_attributes`](mc_upcoming_attributes) Modify the arguments used to generate upcoming events.
- [`mc_upcoming_date_from`](mc_upcoming_date_from) Custom upcoming events date start value for upcoming events lists using date parameters.
- [`mc_upcoming_date_to`](mc_upcoming_date_to) Custom upcoming events date end value for upcoming events lists using date parameters.
- [`mc_upcoming_events_footer`](mc_upcoming_events_footer) Replace the list footer for upcoming events lists. Default value `</ul></div>`.
- [`mc_upcoming_events_header`](mc_upcoming_events_header) Replace the list header for upcoming events lists. Default value `<div class='mc-event-list-container'><ul id='upcoming-events-$hash' class='mc-event-list upcoming-events'$lang>`.
- [`mc_upcoming_events_template`](mc_upcoming_events_template) Pass a custom template to the upcoming events list. Template can either be a template key referencing a stored template or a template pattern using {} template tags.

## my-calendar.php

- [`mc_custom_sidebar_panels`](mc_custom_sidebar_panels) Inject a sidebar panel in the My Calendar admin. Does not replace existing panels.
- [`mc_ignore_404_handler`](mc_ignore_404_handler) Ignore the 404 handler that prevents access to dates outside of the calendar bounds.
- [`mc_modify_default`](mc_modify_default)
- [`mc_modify_default_cb`](mc_modify_default_cb)
- [`mcs_submission_permissions`](mcs_submission_permissions) Filter user capability required to use the My Calendar Pro front-end submissions.

## post-types.php

- [`mc_autoclose_comments`](mc_autoclose_comments) Filter whether event posts should automatically close comments. Default 'true'.
- [`mc_event_access_slug`](mc_event_access_slug) Filter event access taxonomy slug. Default 'mc-event-access'.
- [`mc_event_category_slug`](mc_event_category_slug) Filter event category taxonomy slug. Default 'mc-event-category'.
- [`mc_event_exclude_from_search`](mc_event_exclude_from_search) Should My Calendar post types be excluded from search. Default false.
- [`mc_event_post_type_args`](mc_event_post_type_args) Filter post type arguments for My Calendar events (mc-events).
- [`mc_event_slug`](mc_event_slug) Filter default calendar post type slugs. Default 'mc-events' for events and 'mc-locations' for locations.
- [`mc_has_feeds`](mc_has_feeds) Enable feeds for My Calendar post types.
- [`mc_location_access_slug`](mc_location_access_slug) Filter location access taxonomy slug. Default 'mc-location-access'.
- [`mc_location_exclude_from_search`](mc_location_exclude_from_search) Should location posts be excluded from search? Default true.
- [`mc_location_post_type_args`](mc_location_post_type_args) Filter post type arguments for My Calendar locations (mc-locations).
- [`mc_show_custom_posts_in_menu`](mc_show_custom_posts_in_menu) Should My Calendar post types be shown in admin menus. Default false.

## screen-options.php

- [`mc_input_defaults`](mc_input_defaults)
- [`mc_num_per_page_default`](mc_num_per_page_default)

## tribe.php

- [`mc_filter_price_array`](mc_filter_price_array) Filter My Tickets pricing array for a single ticket.
- [`mc_format_tribe_event_for_import`](mc_format_tribe_event_for_import) Filter event to be inserted from Tribe.
- [`mc_import_tribe_tickets_options`](mc_import_tribe_tickets_options) Filter My Tickets profile data before saving.
- [`mc_imported_event_tribe`](mc_imported_event_tribe) Filter imported event to customize what gets added to database. Return false to skip event.
- [`my_calendar_event_imported_from_tribe`](my_calendar_event_imported_from_tribe) Perform an action after an event has been imported from Tribe Events Calendar to My Calendar.
- [`my_calendar_instance_imported_from_tribe`](my_calendar_instance_imported_from_tribe) Perform an action after an occurrence has been imported from Tribe Events Calendar to My Calendar.

## urls.php

- [`mc_build_url`](mc_build_url)
- [`mc_build_url_root`](mc_build_url_root)
- [`mc_modify_day_uri`](mc_modify_day_uri) Filter the URI used to link days in the mini calendar.
- [`mc_use_embed_targets`](mc_use_embed_targets)
- [`wpml_current_language`](wpml_current_language)
- [`wpml_default_language`](wpml_default_language)
- [`wpml_home_url`](wpml_home_url)
