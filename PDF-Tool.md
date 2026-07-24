The `print_pdf` module requires the use of an external PDF generation tool. Please note that any errors/bugs in those tools need to be reported and fixed by their maintainers.  DO NOT report bugs in those tools in this module's issue queue.

## Supported paths:

* libraries directory (`libraries`) in the webroot
* If Libraries module is installed then any directory supported by Libraries.

## Dompdf

The dompdf tool produces results that are more faithful to the HTML printer-friendly page. Good support of CSS 2.1 and partially CSS3.

Use a version of this tool that is 0.8.2 or newer since it is fully compatible with PHP 7.1, and this module no longer supports older versions. The latest version as of this writing is 3.x.

### Current version:

There are two approaches. Either install with Composer, or download the full release zipfile with the version number in the filename.

Composer:

1. Install with Composer. Print module will scan a `libraries` directory in the
   web root.
2. To install run: `composer require dompdf/dompdf` from the `libraries`
  directory.

Zipfile:

1. Download dompdf from https://github.com/dompdf/dompdf/releases. Make sure
   to download the full release zipfile. Choose the highest version that will
   work with your host.
2. Extract the contents of the downloaded package into one of the
   supported paths, such as `libraries` in the webroot.

General steps:

1. Grant write access to the lib/fonts directory for your webserver user.
2. Review the recommendations for securing your dompdf installation at
   https://github.com/dompdf/dompdf/wiki/Securing-dompdf
3. Check https://dompdf.github.io/ for further information.

## mPDF

The recommended version of this tool is 7.1.0 or newer since it is fully compatible with PHP 7.1, and security support has ended for all prior versions of PHP as of December 31, 2018. The latest version as of this writing is 8.x.

Current version:

1. Install with Composer. Print module will scan a `libraries` directory in the
   web root.
2. To install: `composer require mpdf/mpdf` from the `libraries` directory.

Older version:

1. Download mPDF from https://github.com/mpdf/mpdf/releases.
2. Extract the contents of the downloaded package into one of the
   supported paths.
3. If using mPDF 7.0 or later run 'composer install' in the mpdf directory.
4. To be sure your environment is set up correctly, check the Requirements
   page at https://mpdf.github.io/about-mpdf/requirements-v7.html. The PHP
   mbstring extension (including mbregex, which needs to be explicitly enabled
   in some environments) and gd extension have to be loaded.
5. If upgrading from version 6 or older, visit the settings page on your
   site at http://example.com/admin/config/user-interface/print/pdf and select
   the new path for the "PDF generation tool" setting.
6. Check https://mpdf.github.io/ for further information.