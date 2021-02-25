Welcome to the **Printer, email and PDF versions** wiki! Feel free to edit for clarity and information. There [may be more info in the Drupal documentation](https://www.drupal.org/node/190171) that can be cleaned up and posted here as well.

## Configuration

There are several settings that can be configured in the following places:

 - **Administration > Modules** (admin/modules)

   *  Enable or disable the module. (default: disabled)

-  **Administration > People > Permissions** (admin/people/permissions), under _print module_:
   *  access print: Enable access to the PF page and display of the PF link in
    other pages. (default: disabled)
   *  administer print: Enable access to the module settings page. (default:
    disabled)

-  **Administration > Structure > Content types** (admin/structure/types)
   *  For each content type it is possible to enable or disable the PF link
    via the "Show printer-friendly version link" checkbox. (default:
    enabled)
   *  It is also possible to enable or disable the PF link in individual
    comments via the "Show printer-friendly version link in individual
    comments" checkbox. (default: disabled)

-  **Administration > Configuration > User interface > Printer, email and PDF versions** (admin/config/user-interface/print)
   *  This is where all the module-specific configuration options can be set.

- To modify the template of printer friendly pages, simply edit the
print.tpl.php or the css/print.css files.

- It is possible to set per-content-type and/or theme-specific templates
  which are searched for in the following order: 
   1. print--[format]--node--[type].tpl.php in the theme directory
   2. print--[format].tpl.php in the theme directory
   3. print--node--[type].tpl.php in the theme directory
   4. print.tpl.php in the theme directory
   5. print.tpl.php in the module directory (supplied by the module)

- [format] is either `html`, `mail` or `pdf`, and type is Backdrop's content type (e.g.
  `page`, `post`, etc.)

