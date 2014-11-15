## Config
For basic config values (filepathes, extensions) in `_drf/config.yml`.


htmlextension
: filename extension for html output. Mostly '.html'.

tplextension
: filename extension for [template](templates). Mostly '.html'.

metaseparator
: tag in pages to seperate content and config (`#meta#`).

directory
: filepath for templates, text-source and target for html.


## Meta

Metainformation ([template](templates), comments, meta-description, title etc) can be [defined](Administration) in [yaml](http://www.yaml.org/spec/1.2/spec.html)

* for __each page__ at the bottom of sourcefile after the `#meta#` (can be redefined in config 'ymlseparator').
* or for each __directory__ in `meta.yml` or for the whole site in `source/`.

For 'each page' and 'directory' can be done also with [Webedit](Write).


pagetitle
: mostly used in [HTML Title Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title) for each page

siteTitle
: also used in html title, but for the whole site 

description
: meta description


baseurl
: root url *http://example.com* or *http://example.com/mypage* for absolute URL inside the html. Works also with relative (leave empty).

jsdelivrdomain
: all JS-libraries are loadedwith [jsdelivr.com](http://www.jsdelivr.com), but of course you can setup up your own jsdelivr-fork. (or use another lib source)

template
: used [template](templates)

comment
: allow comments TODO

area
: defines filepath for navigation, sidebar and footer; parts of the page always appear like the menu.

css
: additional css with `url` on a local or external file, or `inline` with direct `<style>` directives.

js
: additional js with `url` on a local or external file, or `inline` with direct `<script>` directives.

jquery
: similar to `js` - `inline`, but with the standard jQuery document.ready (e.g `"$('.fancybox').fancybox();"`)

jsdelivr
: load JS-libraries from [jsdelivr.com](http://www.jsdelivr.com) in a  [single HTTP request](https://github.com/jsdelivr/jsdelivr/#load-multiple-files-with-single-http-request). Seperate with and use a leading `,` (e.g  `",fancybox"`)

d2c
: [data2css](http://umija.org/howto:data2css) adds a class to html-body

cssjsversion
: versioning css and js


Most meta values are in [example.md](https://github.com/klml/drfrederson/blob/master/source/drf/example.md)
