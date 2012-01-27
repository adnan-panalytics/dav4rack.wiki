## Currently In Progress

In this advanced tutorial, we'll setup a Rails 3.1.x site that exposes user specific subdirectories with authentication through Devise.

# Beginning

Please follow the basic Rails 3 setup tutorial first: https://github.com/chrisroberts/dav4rack/wiki/Rails-3

This will leave leave you with a Rails application that exposes the Rails root with no authentication.

# Custom Resource

Our first step is to create a custom resource for us to use.  Within your `app/models` directory, create a model for your WebDAV resources.  In this example, we'll call it `MyResource`:

```ruby
# app/models/my_resource.rb
class MyResource < DAV4Rack::FileResource
end
```

Next, we want to _use_ our new resource instead of the default Resource as were using in the Basic Rails 3 tutorial:

```ruby
# config/routes.rb
mount DAV4Rack::Handler.new(
   :root => Rails.root.to_s,
   :root_uri_path => '/',
   :resource_class => MyAppName::MyResource
), :at => '/', :constraints => { :subdomain => "webdav" }
```

Notice we changed the `:resource_class` to our new resource.  If you start rails now (`rails s`) and goto `webdav.lvh.me:3000` in your WebDAV client, you should see your rails root directory.  Great!