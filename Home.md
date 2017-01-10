# Today I learned
## 30.12.2016
* cookies: warden uses the most specific it finds. When there is `app.domain.com` and `.domain.com` it uses the former. It may cause problems when you do login/logout on multi domain apps.
* vim: `gt` opens file under the cursor. In vim-rails it recognizes partials (http://vim.wikia.com/wiki/Open_file_under_cursor)
* jquery: `$.extend` is mutable: $.extend(a, {key: 'value'}) changes `a`. To make it immutable, use empty object as first param: b = $.extend({}, a, {key: 'value'})

## 3.01.2017
* docker: `docker-compose up` does not rebuild image. To rebuild one need to run `docker-compose build`

## 10.01.2017
* HTTP/JS: when server responds with 304 Not Modified, JS receives 200 OK with cached content from the browser (http://stackoverflow.com/a/12501696/580346)
* coffee: conditional assignment: `?=` assigns if variable is `null`; `||=` assigns if variable is falsey in JS sense (http://stackoverflow.com/a/15649978/580346)