# Enhanced Selects

WP Chosen loads its administration assets globally, then enhances selects only inside recognized WordPress interface containers.

## Common examples

- post and media list-table filters;
- bulk-action controls;
- Media Library grid filters;
- selects inside metaboxes;
- taxonomy add/edit forms;
- profile and settings form tables; and
- Customizer panels.

![WP Chosen applied to administration filters](images/enhanced-post-filters.png)

## Dynamic controls

The plugin refreshes enhanced controls for several WordPress behaviors that alter selects after page load:

- opening and closing postboxes;
- adding a new category from the post editor;
- expanding Publish metabox controls;
- BuddyPress extended-profile option changes; and
- changes to name fields that update the Display Name selector.

## Reading settings

WordPress's Reading screen enables and disables page selectors based on the homepage setting. WP Chosen replaces the small core script for this screen so the enhanced controls update correctly when their disabled state changes.
