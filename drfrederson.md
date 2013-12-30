A simple static site generator powered by PHP, [YAML](config), Markdown and [mustache](templates). Based on [github.com/lonescript/php-site-maker](http://github.com/lonescript/php-site-maker)


There are many other and better [staticsitegenerators](http://staticsitegenerators.net), but I searched for this features and did not found:

* [edit](Write) without texteditor or ssh access. Using __webedit__ on your browser and get a textarea to change and create pages. Even [admin settings](Administration)
* __meta information__ for rendering (template, menue etc) or html metatags are at the __bottom__ of the page and only __optional__
* no indexed or automatic __menu__; just an extra included __page__ with a (nested) list.

Some more small features like titletags from the first heading, etc.


After [setup](Setup) all processing in [_drf/make.php](_drf/make.php) to create static HTML-files from `source/` 'compiled' with all `template/` to `html/`.

Now the __webserver__ can deliver pure html files. If you want an URL without the extension .html, [rewrite](http://stackoverflow.com/questions/10245032/url-rewrite-remove-html/10279744#10279744) in [.htaccess](.htaccess).
