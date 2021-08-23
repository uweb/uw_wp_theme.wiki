We copied over most of the shortcodes and widgets from the uw-2014 theme to the new theme. A few things have changed but mostly we have optimized code and added new features.

Notable:
* **Accordion:** The existing uw-2014 `[accordion]` shortcode has been kept in place, with new features added and updated back-end code and styling. All existing accordions should continue to work. The shortcode now uses Bootstrap collapse, with additional keyboard accessibility added per WAI-ARIA Authoring Practices 1.1.
* **Buttons:** The existing uw-2014 button has been updated to new styling and a new button shortcode has been added. While existing buttons will continue to work, we recommend moving to the new `[uw_button]` shortcode.
* **Grid layout** shortcodes: takes advantage of the updated Bootstrap layouts for more flexible, modern layouts
* **NEW Mega menu** and limited updates to the classic navigation menu, available via Theme Panel.
* **Tilebox:** Minor tweak to modernize styling, otherwise copied exactly. We have expanded the functionality into the new `[uw_card]` shortcode. New features will only be added to `[uw_card]` going forward and we recommend moving tile boxes over to the `[uw_card]` shortcode as the `[box][tile]` shortcode will be removed in a future release.
* **Info box** `info-box` class styling has been modernized.
* **Quick Links** has been rebuilt to improve performance and remove reliance on JavaScript, including accessing admin-ajax.js.
* Removed `[googleapps]` shortcode. Please use `[iframe]` shortcode instead. See [README](https://github.com/uweb/uw_wp_theme#readme) for full details.
* Removed `[youtube]` shortcode. To embed a video or playlist, copy and paste URL into the page or widget.

## Existing uw-2014 shortcodes available in new theme

* Accordion
* Blogroll
* Button
* Custom Link
* Custom Menu
* Grid
* Intro
* Subpage list
* Tagboard
* Tile box
* Trumba
* Trumba RSS

## Existing uw-2014 widgets available in new theme

* UW Campus Map
* UW Image Card
* UW Recent Posts
