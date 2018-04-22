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

now refresh, you should see a node in the page that holds "hello" in it in a black rectangle, lets change the directory node to take a path and get everything it in it, and return other nodes of directories, we'll have to change the name to return the basename from the path that way the tag will show only the directory name not the full path

```ruby
class DirectoryNode
  include Mindmap::Node

  attr_accessor :path

  def name
    File.basename(path)
  end

  def children
    Dir
      .entries(path)
      .select { |file| File.directory?(File.expand_path(file, path)) }
      .map { |file| DirectoryNode.new(path: File.expand_path(file, path)) }
  end

  def children_title
    path
  end

  def view
    :tag
  end
end
```

also we implemented the children_title method to return the path.

the root node should be changed to return the root directory as a first child as follows

```ruby
class RootNode
  include Mindmap::Node

  def children
    [DirectoryNode.new(path: '/')]
  end
end
```

now you'll see that the page shows the root node child `/` then when you open it it'll show you only directories, and you can open any directory as it's an instance of the `DirectoryNode` and any time you open any one of them the path attribute will be passed to create a new instance and render it's children, but you'll notice that the same directory and the parent are present, so lets ignore them

```ruby
  def children
    Dir
      .entries(path)
      .reject { |file| ['.', '..'].include?(file) }
      .select { |file| File.directory?(File.expand_path(file, path)) }
      .map { |file| DirectoryNode.new(path: File.expand_path(file, path)) }
  end
```

we just rejected the '.' an '..' that is included when you get the `entries` of a directory.


now we need to also render the files, as files are exactly the same as the directories but without children lets copy the `directory_node.rb` to `file_node.rb` and remove the children method and children_title along with it as it won't be needed anymore.

```ruby
class FileNode
  include Mindmap::Node

  attr_accessor :path

  def name
    File.basename(path)
  end

  def view
    :tag
  end
end
```

alone it's of no use, we'll have to link it with another node, so lets change the directory node children method to return an instance of the file node if a child is a file and a directory node if it's a directory.

```ruby
  def children
    Dir
      .entries(path)
      .reject { |file| ['.', '..'].include?(file) }
      .map do |file|
        fpath = File.expand_path(file, path)
        File.directory?(fpath) ? DirectoryNode.new(path: fpath) : FileNode.new(path: fpath)
      end
  end
```

so the method now doesn't select only the directories, and depending on the file path type it creates another node of that type, when you refresh the page now it'll show you directories with a button to open it and files as tags without that button as the tag view doesn't show the button if the node didn't define the children method.

now we have our file system browser, but if you wish we can have another view for the file that shows file size, so in that case we won't use the mindmap tag view, but we'll have a view file for the FileNode, so in `views/file_node.html.erb` we'll have the following content

```erb
<div class="content is-inline-block">
  <div class="tags has-addons">

    <span class="tag is-dark is-medium">
      <%= name %>
    </span>

    <span class="tag is-info is-medium">
      <%= size %>
    </span>

  </div>
</div>
```

what we created is another version of the tag view that prints the size beside the file name, now the FileNode needs to have the `size` method, and the `view` method isn't needed anymore as we defined a view specific to the file node.

```ruby
class FileNode
  include Mindmap::Node
  include ActiveSupport::NumberHelper

  attr_accessor :path

  def name
    File.basename(path)
  end

  def size
    number_to_human_size File.size(path)
  rescue
    0
  end
end
```

