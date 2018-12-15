All source code for content is stored in ''source/''. You can write files in

* plain old html
* [markdown extra](http://michelf.ca/projects/php-markdown/extra/)
* using internal wikilinks `[[pagename]]` (for an alternative linktext use markdown `[pagename](./pageurl)`)
* write the on page-[[config]] after `#meta#`-Seperator with [yaml](http://www.yaml.org/)

Edit your website in different ways:

* edit source files direct on the __filesystem__ and with your favourite text-editor. After editing call `./make.sh` in your CLI.
* __webedit__ with the edit button on the page. After 'save' the single page will be created. You can use;
  * with [simplemde-markdown-editor](https://github.com/NextStepWebs/simplemde-markdown-editor)
  * plain textarea
* manage changes via __git__: set [[config]] ```gitsourceupdate: true```, so an existing git repo in source directory will be pulled and pages are created only on new files creates. (use ```https://example.com/_drf/make.php``` as webhook)

There is __no__ file and assethandling, just upload pictures and files in the target directory. There is no reason why a static-site-generator should copy files around. And if you wish some filehandling like renaming, image resizing and cropping, use a specialized software:
* [jQuery-File-Upload](https://github.com/blueimp/jQuery-File-Upload)

You can also edit [admin-settings](Administration).

## Security

[writesource.php](https://github.com/klml/drfrederson/blob/master/_drf/writesource.php) is not protected by any access control. For [[Security]] you have to hide the file `writesource.php` behind .htaccess or similar.   

writesource.php works only with the global [globale configuration](config) `webwrite`. If its `true`, webedit is allowed.

You can set `webwrite` in [meta configuration](config) **only to veil** and not to prevent webedit! 