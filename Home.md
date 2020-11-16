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

## 9.10.2017
* mongoid: timestamps (e.g. `created_at`) are set by the library, not the DB. Because of that when we have multiple clients (e.g. multiple heroku dynos) we cannot rely on timestamps for chronological total ordering (https://github.com/mongodb/mongoid/blob/master/lib/mongoid/timestamps/created.rb#L25)
* mongo: `ObjectID` used as default id has timestamp with 1-second precision; to avoid sub-second collisions, it has a random number part; Because of that random part one cannot use it for chronological order. (http://stackoverflow.com/a/24886642/580346)
* mongo: `BSON::Timestamp` is a mongo-internal timestamp datatype. It  has two parts: 32-bit `timestamp` with 1-second resolution and 32-bit `increment` that is a monotonic counter. If timestamp is is left empty, mongo sets it automatically (in Ruby: `BSON::Timestamp.new(0,0)`). It can be used to provide total chronological order inside one mongo instance.  :arrow_right: what if db is sharded? (https://docs.mongodb.com/manual/reference/bson-types/#timestamps)

## 10.02.2017
* mongo: to update document `_id` document must be copied and the old one deleted (http://stackoverflow.com/questions/4012855/how-update-the-id-of-one-mongodb-document). If one wants to change `_id` type must-do it migration of the old data to have consistent ids :wink:.

## 7.03.2017
* ruby: transforming a hash into hash:
```
> {a: 1, b:2, c:2}.map{|k,v| [k, 2*v]}.to_h
# => {:a=>2, :b=>4, :c=>4}
> {a: 1, b:2, c:2}.reduce({}){|hh,(k,v)| hh.merge(k => 2*v)   }
# => {:a=>2, :b=>4, :c=>4}
```
  * http://blog.lerner.co.il/creating-ruby-hashes-reduce/
  * http://stackoverflow.com/questions/3728014/sum-the-value-of-array-in-hash
  * http://chrisholtz.com/blog/lets-make-a-ruby-hash-map-method-that-returns-a-hash-instead-of-an-array/

* use hash as replacement argument in `String#gsub`: http://batsov.com/articles/2013/10/03/using-rubys-gsub-with-a-hash/

## 10.03.2017
* bash: `less -R` `less` with colours
* bash: `less -m` `less` with percentage

## 29.03.2017
* jQuery: get value from checkbox: `#div_id input:checked`

## 25.05.2017
* regexp: optimization in repeated groups: `/(\d++,)/` can be 100x faster than `/d+,/`
  * http://www.regular-expressions.info/possessive.html
  * http://www.regular-expressions.info/atomic.html
  * http://www.regular-expressions.info/catastrophic.html
## 30.05.2017
* regexp performance: https://swtch.com/~rsc/regexp/regexp1.html
## 3.07.2017
Carrierwave content type detection
```
From: vendor/bundle/gems/carrierwave-0.11.2/lib/carrierwave/sanitized_file.rb @ line 247:
Owner: CarrierWave::SanitizedFile
Visibility: public
Number of lines: 6

def content_type
  @content_type ||=
    existing_content_type ||
    mime_magic_content_type ||
    mime_types_content_type
end
```
```
From: vendor/bundle/gems/carrierwave-0.11.2/lib/carrierwave/sanitized_file.rb @ line 317:
Owner: CarrierWave::SanitizedFile
Visibility: private
Number of lines: 5

def mime_magic_content_type
  MimeMagic.by_magic(File.open(path)).try(:type) if path
rescue Errno::ENOENT
  nil
end
```
```
 MimeMagic.add 'application/octet-stream', extension: 'bin'
```
https://github.com/minad/mimemagic/blob/master/lib/mimemagic.rb

## 20.07.2017
mongodb: documents can expire if you use TTL index:

in mongoid:
```
index({ base_date_for_ttl: 1 }, { expire_after_seconds: 1.day, background: true }) 
```
Document will expire after 1 day after `base_date_for_ttl`. If you set `base_date_for_ttl` to nil, document will not expire.

* https://docs.mongodb.com/manual/tutorial/expire-data/
* https://docs.mongodb.com/manual/core/index-ttl/

## 26.07.2017
### CarrierWave
`CarrierWave::SanitizedFile` ([source](https://github.com/carrierwaveuploader/carrierwave/blob/3c57a0fa4357383b631a42cf2534e441480e1885/lib/carrierwave/sanitized_file.rb)) is a representation of file on file system. It is created by:
  * `CarrierWave::Cache#cache!` [source](https://github.com/carrierwaveuploader/carrierwave/blob/758d2f74214dd285d72c55303fd9fde782156238/lib/carrierwave/uploader/cache.rb#L119)
  * `CarrierWave::Cache#sanitized_file` [source](https://github.com/carrierwaveuploader/carrierwave/blob/758d2f74214dd285d72c55303fd9fde782156238/lib/carrierwave/uploader/cache.rb#L80)
  * `CarrierWave::Storage:File#retrieve_from_cache!` [source](https://github.com/carrierwaveuploader/carrierwave/blob/fa9d1e3d301b03cf2e8457a530c162265f439bf2/lib/carrierwave/storage/file.rb#L87)

It does filename [sanitization](https://github.com/carrierwaveuploader/carrierwave/blob/3c57a0fa4357383b631a42cf2534e441480e1885/lib/carrierwave/sanitized_file.rb#L326) replacing special chars with underscore basing on a [regexp](https://github.com/carrierwaveuploader/carrierwave/blob/3c57a0fa4357383b631a42cf2534e441480e1885/lib/carrierwave/sanitized_file.rb#L29) that can be overridden by `CarrierWave::SanitizedFile.sanitize_regexp=/some_regexp/`.

## 27.07.2017
XML defines only 5 named entities, other are not allowed (`&amp;`, `&lt;`, `&gt;`, `&apos;` and `&quot;`). Use numeric enities or regular UTF if you need (https://stackoverflow.com/a/4787716/580346).

Nokogiri parses invalid XML with entity differently depending on Ruby interpreter.
MRI (skips entity): 
```
[20] pry(main)> doc = Nokogiri::XML('<a>Al&eacute;e&amp;</a>')
=> #(Document:0x2b22c067a468 {
  name = "document",
  children = [ #(Element:0x2b22c067c038 { name = "a", children = [ #(Text "Ale")] })]
  })
```
JRuby parses it as `EntityReferenceNode`
```
[56] pry(main)> doc = Nokogiri::XML('<a>Al&eacute;e</a>')
=> #(Document:0x950 {
  name = "document",
  children = [
    #(Element:0x954 { name = "a", children = [ #(Text "Al"), #(EntityReference:0x95c { name = "eacute" }), #(Text "e")] })]
  })
```
Why should you care? Because you could assume that `Al&eacute;e` will be a single text node (like I did).

## 09.08.2017
### Connect JMX monitoring to JRuby on docker
e.g. [VisualVM](https://visualvm.github.io/)
```
# Dockerfile
EXPOSE 9010
#docker-compose.yml
container:
  ports:
    9010:9010

# host shell
$ docker-compose build container
$ docker-compose run container bash

# docker shell
$ JRUBY_OPTS='-J-Dcom.sun.management.jmxremote -J-Dcom.sun.management.jmxremote.port=9010  -J-Dcom.sun.management.jmxrete.rmi.port=9010   -J-Dcom.sun.management.jmxremote.local.only=false -J-Dcom.sun.management.jmxremote.authenticate=false -J-Dcom.sun.management.jmxremote.ssl=false ' pry

```

In VisualVM: Local -> ADD JMX Connection -> `localhost:9010`

http://www.ethanjoachimeldridge.info/tech-blog/connect-visualvm-docker
https://stackoverflow.com/questions/35466461/how-to-connect-with-jmx-from-host-to-docker-container-in-docker-machine

## 13.11.2017
Dynamic list of ignored errors
```
def do_something(ignored_errors)
 # do something, e.g. call a callable passed in arguments
rescue
  raise unless ignored_errors.any? { |error_class| e.is_a?(error_class) }
end
```

## 17.11.2017
bash,find: Find files with a given pattern and replace that pattern. Useful for renaming Rails resource
```
find . -name 'user_import*' -exec bash -c 'mv $0 ${0/import/set}' {} \;
```

## 23.11.2017
bash: change extensions of all all files in directory
```
for f in *.erb; do mv $f ${f/erb/haml}; done
```
bash replacements
```
$a = "some string"
echo ${a/some/another}
# => another string
```
http://tldp.org/LDP/abs/html/string-manipulation.html

## 29.01.2018
git: show stash diff `git stash show -p`

## 1.02.2018
ruby, regex: `/\s/` regex does not match a non-breaking space (ASCII 160). To match it one needs to use `/[[:space:]]/`
```
pry(main)> c.ord
=> 160
pry(main)> c =~ /\s/
=> nil
pry(main)> c =~ /[[:space:]]/
=> 0
```

## 18.04.2018
rspec: with `--bisect` options runs smaller and smaller subsets of test to detect subset that causes blinking failures (e.g. order dependent specs) https://relishapp.com/rspec/rspec-core/v/3-7/docs/command-line/bisect 

## 29.08.2018
ruby: merge with block:
```
[2] pry(main)> {a: 1, b:2, c:3}.merge({a:11, dd: 144}){|k,l,v| l+v}
=> {:a=>12, :b=>2, :c=>3, :dd=>144}
```
https://apidock.com/ruby/Hash/merge

## 11.2018
ruby: [uniq](https://ruby-doc.org/core-2.2.0/Array.html#method-i-uniq) with block let's you define how to compare objects

## 6.12.2018
rails: active record connection management:
* https://api.rubyonrails.org/classes/ActiveRecord/ConnectionAdapters/ConnectionPool.html#method-i-with_connection
* https://api.rubyonrails.org/classes/ActiveRecord/ConnectionAdapters/ConnectionHandler.html#method-i-clear_active_connections-21
* https://gist.github.com/jjb/cacab45cbc5816238b633ed2228c8290
* http://ruslanledesma.com/2016/04/23/release-connections-thin-and-active-record.html
* https://github.com/janko-m/sinatra-activerecord/issues/62
* https://github.com/macournoyer/thin/issues/307
* https://stackoverflow.com/questions/13675879/activerecordconnectiontimeouterror
* https://stackoverflow.com/questions/45218189/pgunabletosend-no-connection-to-the-server-in-rails
* https://stackoverflow.com/questions/11248808/connection-pool-issue-with-activerecord-objects-in-rufus-scheduler !!!

## 14.03.2019
* elastic - elastic has low and high disk watermarks to manage shards location; passing the low one causes no more shards allocated on that node, passing the high one  causes migration of the shards (https://www.elastic.co/guide/en/elasticsearch/reference/1.5/index-modules-allocation.html)
* bundler: if you call `bundle` from Gemfile, and run `bundle exec` you end up with a fork bomb ;-)

## 12.04.2019
Accounting/bookkeeping:
* https://docs.google.com/document/d/1HDLRa6vKpclO1JtxbGB5NeAYWf8cf1UMGy22o8OZZq4/edit
* https://docs.google.com/document/d/1qhtirHUzPu7Od7yX3A4kA424tjFCv5Kbi42xj49tKlw/edit#heading=h.2ljj6ge3euas
* https://django-hordak.readthedocs.io/en/latest/accounting-for-developers.html

## 7.05.2019
`Rails.application.routes.recognize_path` checks if string is a valid path inside an app. Useful for validating unsafe redirect paths
```
[111] pry(main)> Rails.application.routes.recognize_path('/resorts/1')
=> {:controller=>"resorts", :action=>"show", :id=>"1"}
[112] pry(main)> Rails.application.routes.recognize_path('/resorts/1/asd')
ActionController::RoutingError: No route matches "/resorts/1/asd"
from /home/mrzasa/.rvm/gems/ruby-2.5.3@izydor/gems/actionpack-5.2.2/lib/action_dispatch/routing/route_set.rb:884:in `recognize_path_with_request'
[113] pry(main)> Rails.application.routes.recognize_path('www.malicious.url')
ActionController::RoutingError: No route matches "/www.malicious.url"
from /home/mrzasa/.rvm/gems/ruby-2.5.3@izydor/gems/actionpack-5.2.2/lib/action_dispatch/routing/route_set.rb:884:in `recognize_path_with_request'
```
* https://github.com/OWASP/CheatSheetSeries/blob/master/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.md
* https://github.com/OWASP/railsgoat/wiki/A10-Unvalidated-Redirects-and-Forwards-(redirect_to)

## 20.05.2019
* git: `git whatchanged --since "1 day ago"`

## 29.05.2019
* vim: downcase a word `guaw` (https://stackoverflow.com/a/2966034/580346)

## 11.06.2019
* git refspecs:
  * https://git-scm.com/book/en/v2/Git-Internals-Git-References
  * https://git.seveas.net/the-meaning-of-refs-and-refspecs.html
  * https://git-scm.com/book/pl/v2/Git-Internals-The-Refspec
  
## 14.06.2019
ruby: `Enumerable#find` accepts callable argument `ifnone` that is called when nothing is find:
https://ruby-doc.org/core-2.5.3/Enumerable.html#method-i-group_by
```
pry(main)> [1,3,5,7,9].find{|e| e.even?}
# => nil
pry(main)> [1,3,5,7,9].find(->{99}){|e| e.even?}
# => 99
```

## 16.07.2019
ruby: `method_missing` overrides private methods called directly, but not called with `send`

```
class B
   def method_missing(*args)
     puts args
   end
end

pry> B.new.send(:test)
ArgumentError: wrong number of arguments (given 0, expected 2..3)
from (pry):32:in `test'

pry> B.new.test
test
=> nil
```
https://stackoverflow.com/questions/57065292/passing-test-caused-argumenterror-wrong-number-of-arguments-given-0-expected/57065339#57065339

## 20.03.2020
ruby: you can pass `keyword_init: true` to struct definition to get keyword arguments in constructor:
```
s = Struct.new(:a, :b, keyword_init: true)
s.new(a:12, b:33)
# => #<struct  a=12, b=33>
```
You can easily add defaults there:
```
s = Struct.new(:a, :b, keyword_init: true) { def initialize(a: 1, b:2); super; end  }
s.new
# => #<struct  a=1, b=2>
```

## 28.05.2020

ActiveRecord: if you use `having` not followed by aggregation (e.g. `count`), you'll get a list of model instances:
```
ParticipantList.left_joins(:participants).group('participant_lists.id').having('count(participant_lists.id) = 3')
# => [ParticipantList<>, ParticipantList<>, ...]

ParticipantList.left_joins(:participants).group('participant_lists.id').having('count(participant_lists.id) = 3').count
# => { 123 => 3, 345 => 3, ... }


```

## 16.11.2020
* rails: ActiveRecord has interesting features for handling multiple connections to DB (e.g. one model can read from a primary and another one from a replica): https://github.com/rails/rails/blob/master/activerecord/lib/active_record/connection_handling.rb
