Clone or [download](https://github.com/klml/drfrederson/archive/master.zip), create config from .example and create first version of site.
Used libraries are included as [submodules](http://git-scm.com/book/en/Git-Tools-Submodules).

The public site, where ever it is located (other server, CDN, etc), needs only html and assets (images, css, js) files.
The `_drf/`-directory is needed for changing content. The `make.php` has **no role or user validation**, [protect this](security) against violaton:

* .htaccess for the whole *_drf/*-directory. (Change existing .htaccess to a suitable [Basic access authentication](http://en.wikipedia.org/wiki/Basic_access_authentication))
* use editing only on secure machines like your desktop or intranet and publish all without *_drf/* (e.g. `rsync --exclude=_drf/`)

You can always [admin](Administration)

Run `./make.sh` or [_drf/make.php](_drf/make.php) for the first run.

And start [editing](Write) and [administration](Administration).

```
cd DIRECTORY/
git clone https://github.com/klml/drfrederson.git ./
git submodule init
git submodule update 
cp _drf/config.yml.example _drf/config.yml
./make.sh
echo 'AuthUserFile '"$( readlink -f _drf/.htpasswd  )" >> _drf/.htaccess
htpasswd -c _drf/.htpasswd USERNAME
```
### htaccess

Configure your [.htaccess](.htaccess)

```
DirectoryIndex html/index.html  # startpage

RewriteEngine On
RewriteRule ^([^\.]+)$ html/$1.html [NC,L] # get all content from html directory in the webroot without .html extension
RewriteRule ^(.*)_ver(.*).css$ $1.css [NC,L] # css and js versioning in the filename, not as ?v=1

ErrorDocument 404 /html/404error.html # fancy errorpages, also needed for creating new pages. Add webfolder if not in domainroot /drfrederson/html/404error.html  
```


### Poor man

If you have no access or idea about htaccess, all pages deliverd plain in `html` and with extension `.html`, or: 

* set path [`directory` - `html`](#configyml) to `../` to get all pages in the webroot.
* htmlextension to ` ` (empty) to remove extension.
