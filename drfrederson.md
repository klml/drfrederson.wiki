A simple static site generator powered by PHP, __[YAML-config](config)__, Markdown ([extra](https://michelf.ca/projects/php-markdown/extra/)) and __[mustache templates](templates)__.


There are many other and better [staticsitegenerators](http://staticsitegenerators.net), but I searched for this features and did not found:

* __[edit](Write)__ without texteditor or ssh access. Using __webedit__ on your browser and get a textarea to change and create pages. Even __[admin settings](Administration)__
* __meta information__ for rendering (template, menue etc) or html metatags are at the __bottom__ of the page and only __optional__
* no indexed or automatic __menu__; just an extra included __page__ with a (nested) list.


Some more small features like titletags from the first heading, etc.


All processing happens  in `_drf/make.php`, please beware of any __[security issues](Security)__.


After __[setup](Setup)__ the __webserver__ can deliver pure html files. If you want an URL without the extension .html, [rewrite](http://stackoverflow.com/questions/10245032/url-rewrite-remove-html/10279744#10279744) in [.htaccess](.htaccess).

Initially based on [github.com/lonescript/php-site-maker](http://github.com/lonescript/php-site-maker).
