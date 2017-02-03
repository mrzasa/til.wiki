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

## 19.01.2017
* git: `git add -p` lets you interactively choose changes to be added
* git: `git commit --fixup <commit_id>`   makes a commit message `commit_id` `fixup! <old commit message>` and marks it for rebasing (https://robots.thoughtbot.com/autosquashing-git-commits) :arrow_right:  need to read more 
 
## 21.01.2017
* css: `text-shadow` adds a border to font https://developer.mozilla.org/pl/docs/Web/CSS/text-shadow

## 23.01.2017
* git: find the first commit in the branch  `git log master..branch --oneline | tail -1` http://stackoverflow.com/a/32870852/580346

## 26.01.2017
* git: squash a branch with merge commits, assuming you want to merge it to master: `git rebase -i master` http://stackoverflow.com/a/39407039/580346

## 3.02.2017
* mongoid: embedded relationships are eager loaded by default, one needs to exclude them explicitly. It works on multiple levels so a huge object trees may be fetched from the DB (by @stulentsev)