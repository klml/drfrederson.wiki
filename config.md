Metainformation ([template](templates), comments, meta-description, title etc) can be [defined](Administration) in [yaml](http://www.yaml.org/spec/1.2/spec.html)

* for __each page__ at the bottom of sourcefile after the `#meta#` (can be redefined in config 'ymlseparator').
* or for each __directory__ in `config.yml` or for the whole site in `source/`.
* and as fallback and for filepathes in `_drf/config.yml`.

For 'each page' and 'directory' can be done also with [Webedit](Write).



#### site wide

site-wide configurations, only usable in `_drf/config.yml`.

siteName
: mostly used in the html title,  

baseurl
: root url *http://example.com* or *http://example.com/mypage* for absolute URL inside the html. Works also with relative (leave empty).

htmlextension
: filename extension for html output. Mostly '.html'.

ymlseparator
: tag in pages to seperate content and config (`#meta#`).

path
: filepath for templates, text-source and target for html.

#### page specific

Are used for every single page, overwrites `_drf/config.yml`.

layout
: used [template](templates)

title and description
: [HTML Title Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title) and meta description

comment
: allow comments TODO

area
: defines filepath for navigation, sidebar and footer; parts of the page always appear like the menu.

d2c
: [data2css](http://umija.org/howto:data2css) adds a class to html-body

cssjsversion
: versioning css and js


