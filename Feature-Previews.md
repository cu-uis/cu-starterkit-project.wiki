Currently the CU Starter Kit does not include a default Install Profile like CU Boulder's Web Express project. Sites start with a standard Drupal CMS install screen. We will eventually adopt the [new Starter Kit approach being defined by as part of Drupal's Distribution Modernization Initiative](https://www.drupal.org/project/drupal/issues/3264926), but until then there are still steps to build the site before you can see the functionality. The module like cusys_simple_styleguide and cusys_layout_paragraphs being added now are only configuring the minimal functionality required for automated testing, but you can use these modules to preview functionality that is more flushed out in online.cu.edu.

## Simple Style Guide

To see the equivalent of https://online.cu.edu/simple-styleguide on your own site, follow these steps.
 
1. Enable Twig Tweaks (required for cusys_barrio)
1. Enable cusys_barrio and cusys_claro in admin/appearance
1. Set cusys_barrio as the default theme
1. Set cusys_claro as the admin theme
1. Enable CU Styleguide
1. Go to https://[YOURS-SITE]/simple-styleguide

## CU Layout Paragraphs

Enabling the CU Layout Paragraphs module makes available a WYSIWYG enabled field type and a layout type that can be added to content types.

* Enable CU Layout Paragraphs (dependencies: Layout Paragraphs, Paragraphs, Entity Reference Revisions, Field, File, Layout Discovery).
* In structure view -> Paragraph types, the module provides two types: *content_wysiwyg* and *layout_cu_systems*.
* The WYSIWYG paragraph type is available to use in content types when either the *Text formated, long* or *Text formatted, long with summary* field types are set.

### Enabling the WYSIWYG editor in a content type

1. Edit or create a content type.
1. Choose the Manage fields operation.
1. Add Field -> In the dropdown choose either *Text formatted, long* or *Text formatted long with summary*.
1. Provide a label for the field, save and continue.
1. Set allowed number of vaules - set to default limited | 1.
1. Save field settings.
1. Go to content -> Add content, choose the type you would like to add.
1. The WYSIWYG enabled field(s) for your type are available for adding content.

