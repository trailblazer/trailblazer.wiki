## Builders

Considering you have an Trailblazer operation that list all elements, when using normal user, return elements that User is owner (in our example, we are using a `rolify` like syntax).

```ruby
# sorry, this is an untested version 1.0, but you got the idea
class Thing::Index < Trailblazer::Operation
  builds -> (params) do
    return Admin if params[:current_user].has_role?(:admin)
  end

  def model!(params)
    Thing.with_role(:owner, params[:current_user])
  end

  class Admin < Index
    def model!(params)
      Thing.all
    end
  end
end
```

and the same example porting to Trailblazer 2 would be

```ruby
class Thing::Index < Trailblazer::Operation
  step Nested( :build! )

  def build!(options, current_user:nil, **)
    return Admin if current_user.has_role?(:admin)
    User
  end

  class Admin < Trailblazer::Operation
    step :model!

    def model!(options, params:, **)
      things = Thing.all
      options["model"] = things
    end
  end

  class User < Trailblazer::Operation
    step :model!

    def model!(options, params:, current_user:, **)
      things = Thing.with_role(:owner, current_user)
      options["model"] = things
    end
  end
end
```

Don't inherit from the `Index` operation, otherwise you'll get `stack level too deep` ... if you need common behavior, create something like a `Generic` one and inherits from this.

For further information, check the docs for [Nested: Callable](http://trailblazer.to/gems/operation/2.0/api.html#nested-callable) and how to [pass](http://trailblazer.to/gems/operation/2.0/api.html#nested-input) and [get](http://trailblazer.to/gems/operation/2.0/api.html#nested-output) information to/from Nested operations.