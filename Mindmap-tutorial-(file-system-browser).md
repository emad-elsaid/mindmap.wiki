First we need to install mindmap

```
gem install mindmap
```

generate a new project and go into project directory

```
mindmap new fsbrowser
ch fbbrowser
```

by default mindmap new project is an file system browser as an example, but for the sake of learning lets delete any file under `nodes` 

```
rm nodes/*.rb
```

now lets install a tool to help us hot reload our application, my choice is `reflex` if you have Go installed you can install it with 
```
go get github.com/cespare/reflex
```
if you don't have go you can install any other tool to restart the server when one of the files changes, some tools are listed here https://github.com/cespare/reflex#the-competition

now lets start our server, a mindmap server starts with 
```
mindmap server
```

if you use reflex your command will be 
```
reflex -s mindmap server
```
that tells reflex to run mindmap server and restart it whenever a file changes in that directory.

by default mindmap starts the server as any rack application on port 9292 you can browser to http://localhost:9292 you'll be greeted by a white empty page.

the white page indicates that there was a problem getting your root node children to render, you can checkout the error from terminal, it'll looks something like 

```
[00] NameError: uninitialized constant RootNode
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/activesupport-5.2.0/lib/active_support/inflector/methods.rb:283:in `block in constantize'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/activesupport-5.2.0/lib/active_support/inflector/methods.rb:281:in `each'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/activesupport-5.2.0/lib/active_support/inflector/methods.rb:281:in `inject'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/activesupport-5.2.0/lib/active_support/inflector/methods.rb:281:in `constantize'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/activesupport-5.2.0/lib/active_support/core_ext/string/inflections.rb:68:in `constantize'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/mindmap-0.1.0/lib/mindmap/application.rb:15:in `render_page'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/mindmap-0.1.0/lib/mindmap/application.rb:8:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/cascade.rb:33:in `block in call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/cascade.rb:24:in `each'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/cascade.rb:24:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/tempfile_reaper.rb:15:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/lint.rb:49:in `_call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/lint.rb:37:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/show_exceptions.rb:23:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/common_logger.rb:33:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/chunked.rb:54:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/content_length.rb:15:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/handler/webrick.rb:86:in `service'
[00] 	/home/emad/.rvm/rubies/ruby-2.5.0/lib/ruby/2.5.0/webrick/httpserver.rb:140:in `service'
[00] 	/home/emad/.rvm/rubies/ruby-2.5.0/lib/ruby/2.5.0/webrick/httpserver.rb:96:in `run'
[00] 	/home/emad/.rvm/rubies/ruby-2.5.0/lib/ruby/2.5.0/webrick/server.rb:307:in `block in start_thread'
[00] ::1 - - [22/Apr/2018:00:20:17 +0200] "GET /root HTTP/1.1" 500 68364 0.0105
```

it tries to get the root node but can't find it, lets define our entry node to the graph in `nodes/root_node.rb`

```ruby
class RootNode
  include Mindmap::Node
end
```

Any node class must include the `Mindmap::Node` module, it contain some essential code to render the node and determine the view, now restart the server and refresh the page, it should be still empty, and the terminal showing this error

```
[00] NoMethodError: undefined method `children' for #<RootNode:0x0000559116c72728>
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/mindmap-0.1.0/lib/mindmap/application.rb:19:in `render_page'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/mindmap-0.1.0/lib/mindmap/application.rb:8:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/cascade.rb:33:in `block in call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/cascade.rb:24:in `each'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/cascade.rb:24:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/tempfile_reaper.rb:15:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/lint.rb:49:in `_call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/lint.rb:37:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/show_exceptions.rb:23:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/common_logger.rb:33:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/chunked.rb:54:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/content_length.rb:15:in `call'
[00] 	/home/emad/.rvm/gems/ruby-2.5.0/gems/rack-2.0.4/lib/rack/handler/webrick.rb:86:in `service'
[00] 	/home/emad/.rvm/rubies/ruby-2.5.0/lib/ruby/2.5.0/webrick/httpserver.rb:140:in `service'
[00] 	/home/emad/.rvm/rubies/ruby-2.5.0/lib/ruby/2.5.0/webrick/httpserver.rb:96:in `run'
[00] 	/home/emad/.rvm/rubies/ruby-2.5.0/lib/ruby/2.5.0/webrick/server.rb:307:in `block in start_thread'
[00] ::1 - - [22/Apr/2018:00:23:09 +0200] "GET /root HTTP/1.1" 500 54157 0.0104
```

it needs a `children` method in the `RootNode` object, lets have it a children method, this method should return an array of other nodes, lets make it return an empty array for now

```ruby
class RootNode
  include Mindmap::Node

  def children
    []
  end
end
```

lets restart the server and refresh, now it's a white page with an empty rectangle, and no errors in the terminal, that mean the root node is found, and we got the children (which is empty) and we rendered them successfully and the page got them and rendered them in a new rectangle, now we need some content to it, let write a node called directory, a dummy node with a name and rendered as a tag.

the new node will be defined in `nodes/directory_node.rb` as follows

```ruby
class DirectoryNode
  include Mindmap::Node

  attr_accessor :name

  def view
    :tag
  end
end
```

this directory node will accept "name" as an attribute, and rendered as a tag, the tag view in mindmap needs a `name` method to show it inside a small black box, if you rendered the page now nothing will be changed as the root node didn't provide the directory node as a child so lets do this, the root node should have this children method now

```ruby
  def children
    [DirectoryNode.new(name: 'hello')]
  end
```

now refresh, you should see a node in the page that holds "hello" in it in a black rectangle, lets change the directory node to take a path and get everything it in it, and return other nodes of directories.

```ruby

```