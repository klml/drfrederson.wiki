There is no extra admininterface, edit existing pages with the [edit button](Write)) or create new pages with the error page. All information for the working admin is on [admin.md](https://github.com/klml/drfrederson/blob/master/source/drf/admin.md).

[Configuration](config) is editable on each page after the `#meta#` and in the [meta.yml](https://github.com/klml/drfrederson/blob/master/source/meta.yml)-page.
Sidebar, menues and other page-durable content is stored like a ''normal'' page on [navigation](https://github.com/klml/drfrederson/blob/master/source/area/navigation.md) and [sidebar](https://github.com/klml/drfrederson/blob/master/source/area/sidebar.md) (the concept is well adapted in [Mediawiki Sidebar](https://www.mediawiki.org/wiki/Manual:Interface/Sidebar)).

## Style and JS

All [templates](templates) use external [cdnjs.com](http://cdnjs.com), you can use your own or local files.

CSS and Javascript libraries are maintained in `lib/` as [submodule](http://git-scm.com/book/en/Git-Tools-Submodules)

* [usefulclassroomphrases](https://github.com/klml/usefulclassroomphrases)
* [skeleton](https://github.com/dhg/Skeleton)

Additionally you can have css and js in your [template](templates) directory and local custom files in the `source`.

And css and js with [config](config) (sitewide, per directory or on one page only)

### Custom

Edit custom client-sources (css, js) in [drf-custom-css](https://github.com/klml/drfrederson/blob/master/source/drf/drf-custom-css.css) and [drf-custom-js](https://github.com/klml/drfrederson/blob/master/source/drf/drf-custom-js.js) as "normal" pages
(the concept is well adapted in [Mediawiki UseSiteCss](https://www.mediawiki.org/wiki/Manual:$wgUseSiteCss) and [SiteJs](https://www.mediawiki.org/wiki/Manual:%24wgUseSiteJs)).
