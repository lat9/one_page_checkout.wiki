When a store has enabled the *OPC*'s registered-account handling (setting ***Configuration :: One-Page Checkout Settings :: Enable Account Registration?*** to *true*) and a customer completes their account-registration, the customer is shown a modified version of the `create_account_success` page's content.  That modification removes the display of the customer's primary address information &hellip; since it's not yet been entered.

----------

![create_account_success_register](https://github.com/lat9/one_page_checkout/assets/2685585/6711780e-d0d7-4fed-a965-eeab85522830)

----------

The language-text associated with the changes is found in `includes/languages/english/lang.create_account_success_register.php` and the page-template is found in `includes/templates/template_default/templates/tpl_create_account_success_register.php`.