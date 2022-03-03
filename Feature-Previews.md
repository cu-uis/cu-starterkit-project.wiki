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

