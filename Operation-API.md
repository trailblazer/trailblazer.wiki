## Manual inheritance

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


```ruby
self.contract_class = Thing::Create::Contract
contract do .. end # manual definition
contract ClassName, arbitrary: arguments # TODO: implement me.

self.policy_class = Thing::Policy
self.policy Thing::Policy, :create?
```