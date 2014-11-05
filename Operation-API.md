## Manually inheriting

You can always assign contract and representer manually.
```ruby
class Update < Create
  action :update

  class JSON < self
    self.contract_class = Create::JSON.contract_class
    self.representer_class = Create::JSON.representer_class
  end
end
```