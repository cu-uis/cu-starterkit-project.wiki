Currently the CU Starter Kit does not include a default Install Profile like CU Boulder's Web Express project. Sites start with a standard Drupal CMS install screen. We will eventually adopt the [new Starter Kit approach being defined by as part of Drupal's Distribution Modernization Initiative](https://www.drupal.org/project/drupal/issues/3264926), but until then there are still steps to build the site before you can see the functionality. The module like cusys_simple_styleguide and cusys_layout_paragraphs being added now are only configuring the minimal functionality required for automated testing, but you can use these modules to preview functionality that is more flushed out in online.cu.edu.

## Simple Style Guide

To see the equivalent of https://online.cu.edu/simple-styleguide on your own site, follow these steps.
 
1. Enable Twig Tweaks (required for cusys_barrio)
1. Enable cusys_barrio and cusys_claro in admin/appearance
1. Set cusys_barrio as the default theme
1. Set cusys_claro as the admin theme
1. Enable CU Styleguide
1. Go to https://[YOURS-SITE]/simple-styleguide

## Layout Paragraphs

Enabling the CU Layout Paragraphs Bundle makes available a layout paragraph type along with several for common content patterns, that can be added to content types.

* Enable CU Layout Paragraphs (dependencies: Layout Paragraphs, Paragraphs, Entity Reference Revisions, Field, File, Layout Discovery).
* In structure view -> Paragraph types, the module provides the following Paragraph Types: 
  * Layout: provides different layout options for your content(one/two/three columns)
  * WYSIWYG: a rich text editor field utilizing Drupal CKEditor
  * View Reference: Allows selection of a reference view for display



### Enabling the Paragraphs Content WYSIWYG Editor in a Content Type

1. Edit or create a content type.
1. Choose the manage fields operation.
1. Add Field -> In the field type dropdown, select under *Reference Revisions -> Paragraph*.
1. Provide a label for the field, save and continue.
1. Set *type of item to reference* to *paragraph*.
1. Set *allowed number of values* to *Limited | 1* and save the field settings.
1. Edit the field and set the *reference type* to include *Content: WYSIWYG*.
1. Edit both *manage form display* and *manage display* and set the *widget* and *format* to *layout paragraphs*.
1. Go to content -> Add content, choose the content type to add.
1. The WYSIWYG enabled field(s) for the content present a popup with the WYSIWYG editor.


## Content Bundle

Enabling the CU Content Bundle adds defaults for Formats and Editors and the LinkIt plugin.

## Media Bundle

Enabling the CU Media Bundle adds Drupal Media, Media Library, WebP and Responsive Images. It also adds permissions for base roles.

## Theming

This section will cover installing, configuring and sub-theming for the project.

### CU Base

The CU Base theme is based on the [Bootstrap Barrio](https://www.drupal.org/docs/contributed-themes/barrio-bootstrap-45-drupal-89-theme) theme, which is following the "so far" defined Drupal 10 theming practices.

#### Installation

This will cover the installation the CU Base theme.

1. Enable the Theme by navigating to the Appearance page on your site, which is located at `admin/appearance`
2. Configure the theme by navigating to the theme settings page, which is located at `admin/appearance/settings/cu_base`

#### Configuration

This will walk you through the configuration of the base theme. Configure the theme by navigating to the theme settings page, which is located at `admin/appearance/settings/cu_base`

Bootstrap Settings:

* Layout
  * Container
  * Region
  * Sidebar Position
  * Sidebar First Layout
  * Sidebar Second Layout
* Components
  * Node
  * Buttons
  * Images
  * Navbar Structure
  * Navbar Behavior
  * Tabs (Local Tasks)
  * Messages
* Affix
  * Affix Navbar Top
  * Affix Navbar
  * Affix Sidebar First
  * Affix Sidebar Second
* Scroll Spy
* Fonts & Icons
  * Fonts
    * Select "Roboto Condensed, Roboto"
  * Bootstrap Icons
  * Icons
* Colors
  * System Messages
  * Tables
* Page Element Display
* Logo Image
* Favicon
* Load Library
  * Select "CDN"

#### Sub-theming

### Admin Base

#### Installation

#### Configuration

#### Sub-theming
