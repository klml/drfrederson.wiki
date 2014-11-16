There is no extra admininterface, edit existing pages with the [edit button](Write)) or create new pages with the error page. All information for the working admin is on [admin.md](https://github.com/klml/drfrederson/blob/master/source/drf/admin.md).

[Configuration](config) is editable on each page after the `#meta#` and in the [meta.yml](https://github.com/klml/drfrederson/blob/master/source/meta.yml)-page.
Sidebar, menues and other page-durable content is stored like a ''normal'' page on [navigation](https://github.com/klml/drfrederson/blob/master/source/area/navigation.md) and [sidebar](https://github.com/klml/drfrederson/blob/master/source/area/sidebar.md) (the concept is well adapted in [Mediawiki Sidebar](https://www.mediawiki.org/wiki/Manual:Interface/Sidebar)).

## Style and JS
All provided [templates](templates) use external [jsdelivr.com](http://www.jsdelivr.com) for js-libraries.

### Custom

You can have custom css and js in your [template](templates) directory and local custom files in the `source`. Edit this custom client-sources (css, js) in [drf-custom-css](https://github.com/klml/drfrederson/blob/master/source/drf/drf-custom-css.css) and [drf-custom-js](https://github.com/klml/drfrederson/blob/master/source/drf/drf-custom-js.js) as "normal" pages
(the concept is well adapted in [Mediawiki UseSiteCss](https://www.mediawiki.org/wiki/Manual:$wgUseSiteCss) and [SiteJs](https://www.mediawiki.org/wiki/Manual:%24wgUseSiteJs)).

Additionally you can add css and js per page within the [config](config) (sitewide, per directory or on one page only)