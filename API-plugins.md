API plugins can extend the core Cyclid API within their own namespace, and perform arbitrary actions. This can be used to create an API which can be used by external applications as a callback, or to extend the core functionality of Cyclid itself.

API plugins themselves are easy to write, but the mechanism that makes them work is more complex. The main aim is to abstract the framework (Sinatra) and internal details (ActiveRecord models etc.) from the plugin.

# Controller

The API plugin base provides a Controller which defines Sinatra API endpoints for GET, POST, PUT & DELETE actions. The controller methods provide the internal boilerplate, for example validating that the organization exists, parsing the body (for POST & PUT methods) and retrieving the plugin configuration data. The method then invokes a callback in an external Module that implements the logic to handle the HTTP event.

API plugins do not and _should_ not create their own subclass of the Controller. Instead, they should provide a Module which implements the callback methods the plugin wishes to handle.

# Methods

There are four callback methods, which map directly onto the HTTP verbs that the API plugin controller supports:
```ruby
module Methods
  def get(headers, config)
    ....
  end

  def post(data, headers, config)
    ...
  end

  def put(data, headers, config)
    ...
  end

  def delete(headers, config)
    ...
  end
end
```
The API plugin base provides a set of methods which simply return an HTTP 405 error ("Not implemented") to the caller. A plugin can then implement only the callbacks it needs:
```ruby
def ExampleMethods
  include Api::Methods

  def post(data, headers, config)
    ...
  end
end
```
Here, the Example plugin only wishes to handle HTTP POST events, so only provides it's own implementation for the post callback. By including the Api::Methods 'base' module, the default get, put & delete callbacks will be used (which simply return a 405 error).

# Joining Methods to a Controller

The API plugin class itself provides a single method that simply returns a new Api::Controller instance. It passes in the Module that implements its callback methods, and the two are joined together when the Controller instance is registered in Sinatra.
```ruby
class Example < Api
  def self.controller
    return ApiExtension::Controller.new(ApiExtension::ExampleMethods)
  end
end
```

## Methods, not Classes

You may have noticed that the use of Modules and that the bulk of the plugin itself is actually implemented on a Module, rather than a subclass of the Api plugin class, as most of the other plugins are implemented.

This complication stems from the fact each Sinatra Controller is a Module, which you then `register` into the Sinatra application. Sinatra then calls a `registered` callback method on the Module, passing it the Sinatra Application instance. The callback can then define the API endpoints against the application instance.

Because these are plugins, that requires us to dynamically create a new Module _instance_ that can in turn be registered by Sinatra; the Controller class is actually a subclass of Module, which allows the plugin to create the Module on the fly. Due to the fact that it's quite difficult to create a "submodule" which can overload methods (as you would with a subclass which can overload a method), the Controller itself & the Methods are split in two; this then allows the plugin create it's own module in the normal manner, without having to resort to complex Ruby metaprogramming.