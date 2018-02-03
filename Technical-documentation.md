# Advanced Custom Fields integration

We query the custom post types (Guides, Campaigns, etc.) via a barebones entity system in `site/web/app/lib`. 

Each post type has it's own entity in the `Entity` folder, and we can query all of them via the repository classes in `Repository`. The `fields` directory contains definitions for `array` fields types (these are generally files in ACF). 

