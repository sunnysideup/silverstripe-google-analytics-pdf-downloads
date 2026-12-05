# Track Direct PDF Downloads with Google Analytics

[![Build Status](https://travis-ci.org/sunnysideup/silverstripe-google-analytics-pdf-downloads.svg?branch=master)](https://travis-ci.org/sunnysideup/silverstripe-google-analytics-pdf-downloads)
[![Scrutinizer Code Quality](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-google-analytics-pdf-downloads/badges/quality-score.png?b=master)](https://scrutinizer-ci.com/g/sunnysideup/silverstripe-google-analytics-pdf-downloads/?branch=master)
[![codecov.io](https://codecov.io/github/sunnysideup/silverstripe-google-analytics-pdf-downloads/coverage.svg?branch=master)](https://codecov.io/github/sunnysideup/silverstripe-google-analytics-pdf-downloads?branch=master)

[![Latest Stable Version](https://poser.pugx.org/sunnysideup/google-analytics-pdf-downloads/version)](https://packagist.org/packages/sunnysideup/google-analytics-pdf-downloads)
[![License](https://poser.pugx.org/sunnysideup/google-analytics-pdf-downloads/license)](https://packagist.org/packages/sunnysideup/google-analytics-pdf-downloads)
[![Monthly Downloads](https://poser.pugx.org/sunnysideup/google-analytics-pdf-downloads/d/monthly)](https://packagist.org/packages/sunnysideup/google-analytics-pdf-downloads)

## TL;DR

Tracks direct PDF downloads in Google Analytics: PDF requests are routed through a small page that pushes a `pdf_load` event to the data layer (Google Tag Manager) and then serves the file.

This module is not compatible with other modules that overwrite the assets/.htaccess file.

After installing, add your google analytics code to your yml config like so:
```yml
---
Name: pdf_analytics
---
Sunnysideup\GAPDFDownloads\PDFDownloadController:
  analytics_code: 'G-0000000'
```

-   [API Docs](http://docs.ssmods.com/sunnysideup/google-analytics-pdf-downloads/classes.xhtml)

## Requirements

See [composer.json](composer.json) for details.

### Suggested modules

See [composer.json](composer.json) for details.

## Installation

```shell
composer require sunnysideup/google-analytics-pdf-downloads
```

### Configuration

In the `_config` folder you will find the `google-analytics-pdf-downloads.yml.example`
file that shows options for the configuration of this module.

We recommend that you:

1. copy these `google-analytics-pdf-downloads.yml.example` files into your
   `app/_config` folder (where available - otherwise search for `private static $` in the module to see what can be configured)
2. remove the .example extension,
3. delete the lines you do not care about, and
4. adjust the configurations that you would like to use.

## Contributing

We welcome any contributions.
See [CONTRIBUTING.md](CONTRIBUTING.md) for more details.

## Paid assistance

You can pay us to create an improved / adapted version of this module for your own projects.
Please contact us if you like to find out more: [www.sunnysideup.co.nz](https://www.sunnysideup.co.nz).
For example, we can write tests for this module.

## Author

Sunny Side Up Ltd.

## Looking for Silverstripe Modules?

To find other modules, please visit [ssmods.com](https://ssmods.com/).
