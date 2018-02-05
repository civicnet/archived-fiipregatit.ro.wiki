# Advanced Custom Fields integration

We query the custom post types (Guides, Campaigns, etc.) via a barebones entity system in `site/web/app/lib`. 

Each post type has it's own entity in the `Entity` folder, and we can query all of them via the repository classes in `Repository`. The `fields` directory contains definitions for `array` fields types (these are generally files in ACF). 

# Templating

Templating is done via Mustache (https://github.com/bobthecow/mustache.php). 

Use `TemplateEngine` to render a specific template and pass the data that the template expects. Templates are loaded from `site/web/app/themes/sage/templates/mustache`. 