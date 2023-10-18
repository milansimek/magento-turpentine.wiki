Turpentine is somewhat complex, and affects a rather core part of Magento so
it may be incompatible with some other extensions. Additionally, some webservers
or webserver modules may not play nicely together with Varnish. This page is
an attempt to document both what works, and what doesn't.

Most webservers should just work behind Varnish. Generally the exceptions will
be when the webserver tries to be too "smart" and modifies the generated HTML.

Most extensions should work, though they may require modifications to the
``turpentine_esi_custom.xml`` layout file if they add blocks or pages that
shouldn't be cached. Exceptions would include other caching extensions, and
extensions that override or alter the behavior of the *messages* block.

## Known Compatible

These have been reported to work, please open a bug report if you find otherwise.

### Webservers

  - Apache 2.2
  - Litespeed: Note that you may need to disable the Keep-Alive functionality
  as it is buggy and can result in random 404s for ESI blocks and/or "ESI processing
  not enabled" messages.
  - Nginx

### Magento Extensions and Themes

  - GT_Speed
  - Netzarbeiter_Cache
  - [GoMage LightCheckout](https://github.com/nexcess/magento-turpentine/issues/1030)
  - [Prime Checkout](https://github.com/nexcess/magento-turpentine/issues/1035)
  - [Amazon Payments](https://github.com/nexcess/magento-turpentine/issues/1054)
  - [Magento Instant Cart](https://github.com/nexcess/magento-turpentine/issues/1053)
  - [Ultimo Theme](https://github.com/nexcess/magento-turpentine/issues/1149)

## Known Incompatible

These are known not to work, use them at your own risk.

### Webservers

  - Apache+[mod_pagespeed](http://code.google.com/p/modpagespeed/): Specifically
  the *remove_comments* filter requires ``ModPagespeedRetainComment "esi*"`` and
  the *defer_javascript* filter is just incompatible with Turpentine's AJAX flash
  messages. See [issue #37](https://github.com/nexcess/magento-turpentine/issues/37)

### Magento Extensions and Themes

  - Inchoo AJAX Messages (may not be the exact name): Conflicts with
  Turpentine's AJAX message handling
  - Web and People Custom Menu: Menu does not display when varnish cache is enabled. Problem solved with [this Patch] (https://github.com/nexcess/magento-turpentine/blob/master/contrib/compat-patches/WP_CustomMenu-0.patch).
  - Mirasvit Sphinx Search - causes problems with the header search bar by default, however [can be made to work](https://github.com/nexcess/magento-turpentine/issues/630#issuecomment-157301525) with some tweaking (thanks @samm-git!)
  - Jemoon_Htmlminify - Causes problems with ESI - see [here](https://github.com/nexcess/magento-turpentine/issues/1149)


### Magento Features

  - Built-in Full Page Cache (FPC): A hit on Magento's FPC will not generate
  a new session, which causes Varnish to pass through requests until a visitor
  *does* get a new session. This causes ESI includes to not be parsed as the FPC
  hit does not include the header that tells Varnish to do ESI processing.

### Misc
  - Note regarding simple webserver authorization: Using this extension, Varnish will pass any requests that have an Authorization header directly to the webserver. Meaning that those requests will not be cached.


**Please note** - if you are using *Centos 7* please avoid Varnish 4.0.3 - use either 4.1.x or 3.0.x. [See here](https://github.com/nexcess/magento-turpentine/issues/1088#issuecomment-203065339) for more details.





