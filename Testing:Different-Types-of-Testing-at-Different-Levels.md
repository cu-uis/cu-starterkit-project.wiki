Testing of Dependencies found "Off the Island" -> Drupal.org -> GitHub -> Pantheon.

In addition to these tests, we are also running Transaction Monitoring using Pingdom.

## Off the Island

With version 8 of Drupal and the switch to Composer, the Drupal project shifted to an architecture that looked for the best solution in the larger, open source ecosystem before building a Drupal specific solution. This was referred to as "getting off the island". The core Drupal CMS and contributed modules now utilize hundreds of projects representing tens of thousands of lines of code. The testing for these projects doesn't always align with Drupal's standards. Larger, core dependencies like Symfony and CKEditor are throughly tested before being updated in Drupal and then tested again as part a the very large list of tests every Drupal core release goes through. The testing of the dependencies of contributed modules isn't always as thorough.

## Drupal.org

Every change to the core Drupal CMS now requires 28,361 to pass. Mature contributed modules used by thousands of sites often have some level of test coverage, but the amount of testing can vary and is not required. 

![UI from Drupal.org Automated Testing showing test passing and failing](https://raw.githubusercontent.com/wiki/cu-uis/cu-starterkit-project/images/testing_drupal_org.png)

A popular, mature project like Webform has more than 500 tests. Because Drupal.org offers free testing to contributed modules on multiple versions of Drupal core, we leverage that framework when possible to test projects we manage collaboratively like the [Webform Pardot integration module](https://www.drupal.org/project/webform_pardot).

## GitHub

Currently we are only running a basic Composer Build Check as a GitHub Action. This testing only confirms the the project can be built without error. It doesn't test if the features are working.

[![PHP Composer](https://github.com/cu-uis/cu-starterkit-project/workflows/ComposerBuildCheck/badge.svg)](https://github.com/cu-uis/cu-starterkit-project/actions/workflows/php.yml)

## Pantheon

Pantheon offers Visual Regression Testing (VRT) through its Auto Pilot service. This service creates a clone of the existing dev instance of a site, applies any Upstream or Composer Dependency updates to the code, takes screenshots of specific URLs we've defined and then compares the before and after images. The the amount of change is within the configured threshold, the updates are automatically deployed.

![Pantheon Auto Pilot Status UI](https://raw.githubusercontent.com/wiki/cu-uis/cu-starterkit-project/images/testing_auto_pilot_status.png)

If the VRT exceed the threshold for differences because of changes to the code, content or design, a user with access to the Auto Pilot service would need to manually review the changes and approve them.

![Visual Regression Test in Auto Pilot service on Pantheon](https://raw.githubusercontent.com/wiki/cu-uis/cu-starterkit-project/images/testing_auto_pilot_vrt.png)

## Pingdom

