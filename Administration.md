There is no extra admininterface, edit existing pages with the edit button or create new pages with the error page. All information for the working admin is on [admin.md](source/admin.md).

Configuration is editable on each page after the `#meta#` and in the [config](config)-page.
Sidebar, menues and other page-durable content is stored like a ''normal'' page on [navigation](source/area/navigation.md) and [sidebar](source/area/sidebar.md) (the concept is well adapted in [Mediawiki Sidebar](https://www.mediawiki.org/wiki/Manual:Interface/Sidebar)).

## Style and JS

CSS and Javascript libraries are maintained in `lib/` as [submodule](http://git-scm.com/book/en/Git-Tools-Submodules)

* [CSS-Mini-Reset](https://github.com/vladocar/CSS-Mini-Reset/)
* [usefulclassroomphrases](https://github.com/klml/usefulclassroomphrases)
* [skeleton](https://github.com/dhg/Skeleton)

Additionally you can have css and js in your template directory and local custom files in the `source`.

### Custom

Edit custom client-sources (css, js) in [drf-custom-css](source/drf-custom-css.css) and [drf-custom-js](source/drf-custom-js.js) as "normal" pages
(the concept is well adapted in [Mediawiki UseSiteCss](https://www.mediawiki.org/wiki/Manual:$wgUseSiteCss) and [SiteJs](https://www.mediawiki.org/wiki/Manual:%24wgUseSiteJs)).

