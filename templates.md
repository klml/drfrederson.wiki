drfrederson is using [mustache](https://github.com/bobthecow/mustache.php), it is [logic-less in a religious way](http://upstatement.com/blog/2013/10/comparing-php-template-languages-for-wordpresss/), but you can use [mustache](http://mustache.github.io/) in JavaScript on your client.(TODO;)

There are three bundle of data in the template:

* *source* with raw content (e.g markdown) and [pathinfo](http://php.net/manual/de/function.pathinfo.php) from your sourcefile
* *meta* with all nested [configuration](config) from source directories and your page
* *content* contains all html, structured in __areas__, according [wai-aria landmarks](http://www.w3.org/TR/wai-aria/roles#landmark). Area sourcefiles are defined in config, only the area 'main' is the page prose itself.

For additional html in head or body (trackingscripts e.g.) you have the areas ''additionalhead'' and ''additionalbody''.

Out of box there is only one example template: `template/plain.html` with no [CSS framework](//en.wikipedia.org/wiki/CSS_framework) (bootstrap etc.) in it.
Its [using](Administration) external CDN [jsdelivr.com](http://www.jsdelivr.com).

Fel free to change `plain.html` or add your own .

## dependencies

For [webedit](Write) you must add the [HTML metatag](http://www.w3.org/wiki/HTML/Elements/meta) [dcterms.source](http://dublincore.org/documents/dcmi-terms/#terms-source) (referenced from [whatwg.org MetaExtensions](http://wiki.whatwg.org/wiki/MetaExtensions#Registered_Extensions) ) with the path to source (e.g. markdown) `source.websourcepath`.

```
<link rel="schema.dcterms" href="http://purl.org/dc/terms/">
<meta name="dcterms.source" content=""/>
```

To create a new page from 404, you must have at least inline js:

```
{{#meta.js}}
  {{#inline}}
    <script type="text/javascript">
        {{{inline}}}
    </script>
  {{/inline}} 
{{/meta.js}}

```