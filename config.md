## Config
For basic config values (filepathes, extensions) in `_drf/config.yml`.

* __htmlextension__: filename extension for html output. Mostly '.html'.
* __tplextension__: filename extension for [template](templates). Mostly '.html'.
* __namespaceseparator__: separator in output html filename and there for in the URL. Mostly ':'.   
* __metaseparator__: tag in pages to seperate content and config (`#meta#`).
* __defaulttemplate__: used template name
* __gitsource__: pulls a git repo in source directors and creates pages only from new files.
* __sourceexclude__: exclude files from generating. eg '.git'
* __directory__: filepath for templates, text-source and target for html.
  * __area__: defines filepath for navigation, sidebar and footer; parts of the page always appear like the menu.



## Meta

Metainformation ([template](templates), comments, meta-description, title etc) can be [defined](Administration) in [yaml](http://www.yaml.org/spec/1.2/spec.html)

* for __each page__ at the bottom of sourcefile after the `#meta#` (can be redefined in config 'ymlseparator').
* or for each __directory__ in `meta.yml` or for the whole site in `source/`.

For 'each page' and 'directory' can be set also with [webedit](Write).

### functional
Metatags with function in drfrederson:

* __publish__ `false` prevents drfrederson from building pages (default: true).
* __template__: used [template](templates) for rendering.
* __sidebar__: overwrites the [area](templates) `sidebar`.
* __webedit__: prevents the [webedit](https://github.com/klml/drfrederson/wiki/Write). This is not a [[Security]] feature.

### free
Not used by drfrederson, but useful for templates:
 
* __pagetitle__: mostly used in [HTML Title Element](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/title) for each page
* __siteTitle__: also used in html title, but for the whole site 
* __description__: meta description
* __baseurl__: root url *http://example.com* or *http://example.com/mypage* for absolute URL inside the html. Works also with relative (leave empty).
* __jsdelivrdomain__: all JS-libraries are loadedwith [jsdelivr.com](http://www.jsdelivr.com), but of course you can setup up your own jsdelivr-fork. (or use another lib source)
* __css__: additional css with `url` on a local or external file, or `inline` with direct `<style>` directives.
* __js__: additional js with `url` on a local or external file, or `inline` with direct `<script>` directives.
* __jquery__: similar to `js` - `inline`, but with the standard jQuery document.ready (e.g `"$('.fancybox').fancybox();"`)
* __jsdelivr__: load JS-libraries from [jsdelivr.com](http://www.jsdelivr.com) in a  [single HTTP request](https://github.com/jsdelivr/jsdelivr/#load-multiple-files-with-single-http-request). Seperate with and use a leading `,` (e.g  `",fancybox"`)
* __d2c__: [data2css](http://umija.org/howto:data2css) adds a class to html-body
* __cssjsversion__: versioning css and js


Most meta values are in [example.md](https://github.com/klml/drfrederson/blob/master/examples/source/drf/example.md)
