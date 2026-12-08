=== VK Block Patterns ===
Contributors: vektor-inc,kurudrive,rickaddison7634,kaorock72,una9,shimotomoki,doshimaf
Donate link:
Tags: Guternberg, Block Pattern
Requires at least: 6.7
Tested up to: 7.2
Requires PHP: 7.4
Stable tag: 1.39.3
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

You can make and register your original custom block patterns.

== Description ==
When you activate this plugin that create new custom post type for custom block patterns. If you register custom patterns that you can select registered block patterns on edit screen.

== Changelog ==

= 1.39.3 =
[ Other ] Updated "Tested up to" to WordPress 7.2.

= 1.39.2 =
[ Security Fix ] Updated the bundled vk-admin library from 0.8.1 to 0.8.3, which adds safety measures for externally fetched content shown in the admin screen.

= 1.39.1 =
[ Bug Fix ] Fixed an issue where the initial pattern setting (auto add / show in candidate) was cleared every time the pattern was saved.
[ Bug Fix ] Fixed an issue where the target post type in the initial pattern setting could fail to save when changed together with the add method, preventing patterns from being auto-inserted into new posts.
[ Bug Fix ] Fixed an issue where the target post type in the initial pattern setting appeared to be selected (showing the first option) even when nothing had been chosen.

= 1.39.0 =
[ Specification change ] Removed the "vk-cols--reverse" and "vk-cols--hasbtn" custom classes from patterns, using core block features instead; the CSS itself is kept so existing users are unaffected.

= 1.38.0 =
[ Specification change ] Reverted the "Fit columns" breakpoint unification introduced in 1.37.0, restoring the previous 600px/782px breakpoints.

= 1.37.0 =
[ Specification change ] Removed custom classes from patterns where they are no longer needed due to core and plugin updates.

[ Specification change ] Unified the "Fit columns" breakpoint at 782px so columns stack the same way as core columns.

[ Specification change ] Removed the "vk-cols--media" custom class from patterns, as the same layout is now achievable with core blocks; the CSS itself is kept so existing users are unaffected.

[ Bug Fix ] Fixed an issue where the vbp-editor-panel script was loaded on the widget editor screen, causing a PHP notice about wp-editor being enqueued.

[ Bug Fix ] Fixed the settings screen admin CSS/JS not refreshing in the browser after an update, and the left sidebar navigation being clipped when admin notices appear.

[ Bug Fix ] Fixed the "half content width" column layout where spacing was unexpectedly removed between 600px and 782px, causing columns to stick together.

[ Bug Fix ] Fixed the editor preview where the "Reverse columns" option was applied below 782px instead of at 782px and above, so it now matches the front-end column layout.

= 1.36.0 =
[ Specification change ] Update Block Patterns
[ Specification change ] Migrate meta box to block editor native sidebar panel for WordPress 7.0 RTC (Real-Time Collaboration) compatibility.

= 1.35.2 =
[ Bug Fix ] Fix dist zip structure containing incorrect dist/ prefix path

= 1.35.1 =
[ Bug Fix ] Fix pattern images being corrupted during dist build process due to Gulp 5 encoding change

= 1.35.0 =
[ Add Function ] Enable theme patterns for all themes, not only X-T9.

= 1.34.6 =
[ Bug fix ] Fix cache clear button.

= 1.34.5 =
[ Other ] Skip API calls on frontend to reduce server load

= 1.34.4 =
[ Other ] Reduce the load on the VK Pattern Libraries API
[ Other ] Allow configuring the number of patterns received in a single batch

= 1.34.3 =
[ Other ] Reduce the load on the VK Pattern Libraries API

= 1.34.2 =
[ Bug fix ] Fix an issue where X-T9 theme patterns were not added to Favorites.

= 1.34.1 =
[ Other ] Add a version to the information sent to the VK Patterns API

= 1.34.0 =
[ Other ] It is now possible to obtain X-T9 patterns from the pattern library.

= 1.33.5 =
[ Other ] The slider pattern has been updated due to a recovery issue occurring with the slider in the latest version of VK Blocks.

= 1.33.4 =
[ Other ] Update license notice
[ Other ] Fix label text of the “Disable X-T9 patterns in VK Pattern Library” control.
[ Other ] Changed the pattern library submenu link to open in a new tab.
[ Bug fix ] Fixed an issue where color settings in some blocks of the post list pattern were not applied from the editor.

= 1.33.2 =
[ Specification Change ] Temporarily hide the alert about the unregistered email in the pattern library.

= 1.33.1 =
[ Bug fix ][ 6.8 ] Adapt to the Cover block specification changes in WordPress 6.8

= 1.33.0 =
[ Other ] Pattern update
[ Bug fix ] Fix console error of pattern library button.
[ Bug fix ] Fix an issue with the CSS not loading correctly in the admin toolbar.

= 1.32.4 =
[ Design tuning ] Fixed "Fit columns alignfull" so that "Outer" also has full width.

= 1.32.3 =
[ Bug fix ] Handling the issue where the admin screen does not display on 1.32.2

= 1.32.2 =
[ Bug fix ] Fixed errors that occur on the site editor.

= 1.32.1 =
[ Bug fix ] The auto insert supports the post type created by Custom Post Type UI.

= 1.32.0 =
[ Update ] Adjust all patterns

= 1.31.2 =
[ Bug fix] Fix Cross-Site Request Forgery vulnerability.

= 1.31.1 =
[ Bug fix] Fix Broken Access Control vulnerability.

= 1.31.0 =
[ Update ] FAQ Pattern

= 1.30.5 =
[ Bug fix ] Fixed a bug where, when uploading an image from the 'Media' post type, the image would end up being saved in a directory other than the one for the month of upload.

= 1.30.4 =
[ Other ] Update table pattern name ( Japanese only )

= 1.30.3 =
[ Bug fix ] Cope with failer of get_post_type_object() ( For example, when a post type is deleted )

= 1.30.2 =
[ Bug fix ] Fix in case of specify default post type ,can't use on the other post type
[ Bug fix ] Fix where selecting 'Unspecified' for 'How to Add Patterns.' would return to 'Show in Candidate'.

= 1.30.0 =
[ Update ] Fill width slider Pattern

= 1.29.7 =
[ Bug fix ] Fix PHP Error

= 1.29.1 =
[ Bug fix ] roll back 1.28.0

= 1.29.0 =
[ Add Patterns ] X-T9 Post List Pattern
[ Bug fix ] Fix mobile Table style
[ Other ] Update VK Admin to composer version

= 1.28.0 =
[ Specification Change ] Change post type label

= 1.27.3 =
[ Update ] Fix title Media column pattern

= 1.27.2 =
[ Other ] Update default pattern setting UI

= 1.27.1 =
[ Add Function ] Add functions to automatically insert a registered pattern as the template for a post type
[ Specification Change ] Change pattern category constitution and Update Block Patterns
[ Specification Change ] Requires at least: 6.0

= 1.26.1 =
[ Bug fix ] Fix php error

= 1.26.0 =
[ Add ] Add functions to insert a registered pattern as the initial pattern for a post type
[ Specification Change ] When editor screen opend, pattern cache will be deleted.
[ Specification Change ] Change to disable WordPress Default pattern on default setting
[ Specification Change ] Add uninstall.

= 1.25.6 =
[ Bug fix ][ Fit column ] fix gap on edit screen

= 1.25.5 =
[ Bug fix ][ Fit bunner ] fix background transparent

= 1.25.4 =
[ Specification Change ] Changed to cache pattern api data.
[ Fix ] Add Snackbar when success save setting or not.

= 1.25.3 (Beta) =
1.25.4 Beta release

= 1.25.2 =
[ Bug fix ] Fix Setting Page Layout bug ( vk admin 2.6.0 )

= 1.25.1 =
[ Bug fix ] Fix Setting Page Layout bug

= 1.25.0 =
[ Add ][ Japanese ] Add combination with X-T9 Patterns.
[ Fix ][ Japanese ] Fix API Alert.
[ Fix ][ Japanese ] Fix VK Pattern Library Linkage description.

= 1.24.2 =
[ Other ] Admin text tuning

= 1.24.1 =
[ Other ] Admin text tuning

= 1.24.0 =
[ Other ] Update admin library

= 1.23.0 =
[ Update ] Update CTA Pattern
[ Other ] Add Pattern Lib notice

= 1.22.0 =
[ Fix ] Setting screen
[ Update ] Update CTA Pattern

= 1.21.0 =
[ Update ] Update CTA Pattern

= 1.20.6 =
[ Fix ] Setting screen

= 1.20.1 =
[ Fix ][ Japanese ] Fix API URL.

= 1.20.0 =
[ Add ] Built-in Patterns Setting
[ Add ][ Japanese ] Add combination with VK Patterns.
[ Design bug fix ] .vk-cols--hasbtn change to not recommend.

= 1.19.0 =
[ Design tuning ] .vk-cols--fit can now be used in free version
[ Design tuning ] .vk-fit-map can now be used in group blocks
[ Delete ] Delete some deprecated patterns

= 1.18.0 =
[ Specification Change ] Cope with WordPress 6.0 CSS
[ Bug fix ] Display Patterns of "VK Block Pattern" on WP 6.0

= 1.17.4 =
[ Other ] Cope with 6.0

= 1.17.3 =
[ Bug fix ] reregister grid col card pattern

= 1.17.2 =
[ Add style ] Add Table th bg class

= 1.16.5 =
[ Bug fix ] Admin transration

= 1.16.1 =
[ Add ][ Japanese ] Add VK Pattern Library link to block editor
[ Add style ] Add Table class
[ Add ][ English ] Staff Pattern

= 1.15.0 =
[ Add ] Grid col Card block pattern

= 1.14.0 =
[ Add ][ English ] add feature pattern
[ Other ] Recovery

= 1.13.3 =
[ Bug Fix ][ Fitbanner ][ 5.9 ] Fix hover

= 1.13.2 =
[ Add ][ English ] add feature pattern
[ Bug Fix ][ Column Menu ] Fix hover

= 1.13.1 =
[ Bug fix ] Fix fit column on WordPress 5.9

= 1.13.0 =
[ Specification Change ] Cope with WordPress 5.9

= 1.12.6 =
[ Bug fix ] recovery update

= 1.12.5 =
[ Bug fix ] recovery update

= 1.12.4 =
[ Bug fix ][ Japanese ] Fix fit column revers margin

= 1.12.3 =
[ Bug fix ][ Japanese ] Fix column fit bnr edit screen css

= 1.12.2 =
[ Bug fix ] Fix .vk-cols--media.vk-cols--reverse on mobile

= 1.12.1 =
[ Design tuning ] vk-cols--reverse and add class vk-aligncenter--mobile
[ Specification Change ] Change some patterns
[ Bug fix ] PHP notice

= 1.12.0 =
[ Add Pattern ][ Japanese ] Social Profile
[ Pattern Tuning ][ PR Column ] Cope with has button

= 1.11.0 =
[ Bug fix ][ Japanese ][ Section CTA ] Pattern tuning

= 1.10.1 =
[ Bug fix ][ Japanese ][ Column banner / Column menu ] add padding bottom in mobile screen

= 1.10.0 =
[ Add Pattern ][ Japanese ] Staff
[ Add Pattern ][ Japanese ] Grid Column Flow
[ Specification Change ][ Japanese ] Full wide fit column

= 1.9.0 =
[ Add Pattern ][ Japanese ] Plain title and text
[ Add Pattern ][ Japanese ] Title / text / image greeting
[ Delete Pattern ][ Japanese ] Service flow Card
[ Delete Pattern ][ Japanese ] Service flow Card Offset BG margin-right 5%
[ Delete Pattern ][ Japanese ] Service flow Card Offset BG margin-left 5%
[ Delete Pattern ][ Japanese ] Media and Text Offset BG 25%
[ Delete Pattern ][ Japanese ] Works  Media Offset BG margin-right 5%
[ Delete Pattern ][ Japanese ] Works  Media Offset BG margin-left 5%

= 1.8.0 =
[ Add Pattern ][ Japanese ] Plain title and text
[ Add Pattern ][ Japanese ] Title / text / image greeting
[ Add Pattern ][ Japanese ] Service flow Card
[ Add Pattern ][ Japanese ] Service flow Card Offset BG margin-right 5%
[ Add Pattern ][ Japanese ] Service flow Card Offset BG margin-left 5%
[ Add Pattern ][ Japanese ] Media and Text Offset BG 25%
[ Add Pattern ][ Japanese ] Works  Media Offset BG margin-right 5%
[ Add Pattern ][ Japanese ] Works  Media Offset BG margin-left 5%

= 1.7.0 =
[ Other ] Cope with block pattern cconvert (WP5.8)

= 1.6.1 =
[ Bug fix ] Cope with not allow mb_convert_encoding() server

= 1.6.0 =
[ Add Pattern ][ Japanese ] Column Fit
[ Add Pattern ][ Japanese ] Column Menu
[ Add Pattern ][ Japanese ] Column Banner
[ Add Pattern ][ Japanese ] Column Media
[ Add Pattern ][ Japanese ] Full fit map

= 1.5.3 =
[ Bug fix ] fix block recovery for VK Blocks ( Pro ) 1.9.2

= 1.5.2 =
[ Bug fix ] fix block recovery

= 1.5.1 =
[ Other ] Version Only

= 1.5.0 =
[ Pattern Tuning ][ All ] Block Recovery and Change Spacer

= 1.4.1 =
[ Pattern Tuning ][ Japanese ] Service Pro 01
[ Pattern Tuning ][ Japanese ] Company Free 01

= 1.4.0 =
[ Add Pattern ][ Japanese ] Privacy Policy

= 1.3.0 =
[ Add Pattern ][ Japanese ] Content Service
[ Add Pattern ][ Japanese ] Content Front Page (Starter)
[ Add Pattern ][ Japanese ] Content Company
[ Add Pattern ][ Japanese ] Section PR Column Free 02
[ Add Pattern ][ Japanese ] Section PR Iconset Free 02
[ Add Pattern ][ Japanese ] Section PR Content Free Full width
[ Add Pattern ][ Japanese ] Section Service Flow Free
[ Add Pattern ][ Japanese ] FAQ Free 01

= 1.2.2 =
[ Bug fix ] Fix PHP Undefined error

= 1.2.1 =
[ Bug fix ][ PR Column ] Fixed a bug that the border of the image is displayed twice

= 1.2.0 =
[ Add Pattern ][ Japanese ] Contact 2
[ Add Pattern ][ Japanese ] Company 2

= 1.1.0 =
[ Add Pattern ] PR Column Pattern

= 1.0.4 =
[ Bug fix ] fix block recovery

= 1.0.3 =
[ Bug fix ] fix block recovery

= 1.0.2 =
[ Bug fix ] fix is_plugin_active() php error

= 1.0.1 =
[ Other ] Delete vain file

= 1.0.0 =
[ Add Function ] Add Block Patterns

= 0.3.1 =
[ Bug fix ] Fix critical error by load vk admin path

= 0.3.0 =
[ Specification Change ] Change display order up

= 0.2.4 =
[ Other ] add .org banner

= 0.2.3 =
[ Other ] add .org banner

= 0.2.2 =
[ Other ] Delete Development files again

= 0.2.1 =
[ Other ] Delete Development files

= 0.2.0 =
[ Other ] Add setting page link

= 0.1.0 =
[ Add function ] Add role function
