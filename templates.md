Using [mustache](https://github.com/bobthecow/mustache.php), it is [logic-less in a religious way](http://upstatement.com/blog/2013/10/comparing-php-template-languages-for-wordpresss/), but you can use [mustache](http://mustache.github.io/) in JavaScript on your client.(TODO;)

There are three bundle of data in the template:

* *source* with raw content (e.g markdown) and [pathinfo](http://php.net/manual/de/function.pathinfo.php) from your sourcefile
* *meta* with all nested [configuration](config) from source directories and your page
* *content* contains all html, structured in __areas__, according [wai-aria landmarks](http://www.w3.org/TR/wai-aria/roles#landmark). Area sourcefiles are defined in config, only the area 'main' is the page prose itself.

For [webedit](Write) add the [HTML metatag](http://www.w3.org/wiki/HTML/Elements/meta) [dcterms.source](http://dublincore.org/documents/dcmi-terms/#terms-source) (referenced from [whatwg.org MetaExtensions](http://wiki.whatwg.org/wiki/MetaExtensions#Registered_Extensions) ) with the path to source (e.g. markdown) `source.websourcepath`.

```
<link rel="schema.dcterms" href="http://purl.org/dc/terms/">
<meta name="dcterms.source" content=""/>
```

For additional html in head or body (trackingscripts e.g.) you have the areas ''additionalhead'' and ''additionalbody''.

## Existing templates

* `template/kickstart.html` [HTML KickStart](http://www.99lime.com/elements/) (default by [global config](config))
* `template/skeleton.html` [getskeleton.com](http://www.getskeleton.com)
* `template/purecss.html` [purecss.io](http://purecss.io)
* `template/plain.html` with nothing

All templates [use](Administration) external [jsdelivr.com](http://www.jsdelivr.com).
