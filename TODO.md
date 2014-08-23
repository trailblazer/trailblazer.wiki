* make `::model_name` to `#model_name` in form helpers.

# Generators

´´´ruby
    config.generators.stylesheets = false
    config.generators.javascripts = false
    config.generators.helper      = false
´´´

Or --skip-helper --skip-assets

# Persistance

AR models should contain has_many and friends, only. The only public API will be #update_attribute (NO validations, NO callbacks). This is a private class and not allowed to be used outside the Facade.

Facades will wrap the data object and only allow finders and the low-level `#update_attributes`. These models can be used for hard-core modifications.

A Reform::Contract will validate the data and send it to the Facade (optional).

A Workflow will handle callbacks (optional), one class per context.

# FormBuilder
* detect nested attributes without `respond_to?(:songs_attributes=)`
* No more wrapper like `params[:profile]` when building the form, make it exactly as when writing an API.

# URL helpers
* instead of `admin_order_path` and `order_path`, decorate and do `order.path` in both views.
* complain/warn when passing in options (eg format) that doesn't work
* simplify polymorphic URL generation (`polymorphic_routes` is just horrible).

# Contracts

* work on making Reform a contract validator, too, and integrate that with disposable/AR.

# Cache
cache keys for controller/cells/data and mechanism to expire them

# Cronjobs/Bg

run separate server instance and trigger via HTTP instead of rails/runner, which always causes trouble (gemsets, ...)

# Explicit Autoloader

Instead of hoping that a constant is missing and triggers `const_missing`, go through directories and simply call `autoload`. (`Comment::Cell`).

# Validations

Rewrite ActiveModel::Validation and make it less coupled to objects and usable without ActiveSupport.

# Routing 

* Allow adding routes in the controller
 
    ```ruby
      class Comment::Controller < ..
        route :comments

        route :review
        def review
    ```

# Controller

* No controller tests anymore but real integration tests that simply assure the Operation/Endpoint gets the correct values. This verifies that 1. the routing works and 2. the parameters come in correctly. Everything else is in the Op test.


# Responders

```ruby
    def to_format
      if get? || !has_errors? || response_overridden?
        default_render
      else
        display_errors
      end
    rescue ActionView::MissingTemplate => e
      api_behavior(e)
    end
```

I find it wrong to try rendering the template, if that fails, got to `api_behaviour`. This way, when I have `show.haml` and render a JSON show, it tries to render the haml template (because no .html). It feels clumsy to initiate the rendering stack for that.