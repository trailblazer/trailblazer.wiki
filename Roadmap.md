# Operation (2.1.x)

## Generic Error object

Maintain a mutable generic object that collects all errors (also in the contract).

### Railway Tracing

After invoking an operation, it's often necessary to know the execution path of the railway and where we jumped to the left track, for example. This is helpful for interpreting the result as well as handling errors within the operation before it terminates.

The API could be as follows.

```ruby
options["trace"].path #=> tracing object to expose path
```

### Incoming Contracts

We want **typing** for steps.

```ruby
# @signature (User current_user:)
class MyCallable
  def call(options, current_user:, **)
```

Typing the incoming arguments will reduce stupid `NilError` exceptions and missing or wrong parameter handing to a minimum. Behind the scenes, we can easily implement that with `dry-types`.

https://github.com/trailblazer/trailblazer/issues/169

### Outgoing Contracts

Aka *artifact contract*. Similar to ingoing, we could also allow specifying what has to be **provided by a step** (or an entire operation).

```ruby
# @signature (User current_user:)
# @return (Song model, Result result.model)
class MyCallable
  def call(options, current_user:, **)
```

This is super helpful in big projects to enforce protocols for developer working on steps in isolation. Currently, this can only be done via operation tests (which is great, but this throws errors earlier).

### Evaluation Context

We will separate control flow and implementation even more. E.g., many users implement operations defining the flow, and have Elixir-like functional modules to implement what's going to happen.

```ruby
module MyImplementation
module_function
  def model!(options, **)

  end

  # ... more here.
end
```

When running an operation, this will be injectable. 

```ruby
Create.(params, "context": MyImplementation)
```

### Options/Skills Object

Should the options object have a `Struct`-like API?

```ruby
options.keys
options[:current_user]
options["current_user"]
options.current_user
```

### Testing

`rspec-trailblazer` and `trailblazer-development` will introduce better matchers for testing operations without having to clutter tests with assertions.

An exception will be thrown for failed operations when using it as a factory.

We also want to provide better factory support for input hashes, as well as "traits" from FactoryGirl.

### Workflows and State Machine

We started work on BPMN support for Trailblazer with activities, deciders, processes, suspend/resume for inter-request handling, and more. This will replace complex workflow hacks in Ruby with a generated circuit that then uses a Ruby state machine to execute the workflow.

Currently, this is under development and will be provided as a paid gem.

<img src="https://raw.githubusercontent.com/trailblazer/trailblazer.github.io/f6/images/Screenshot_2017-02-21_10-02-12.png">

The `circuit` gem provides basic mechanics for workflows, the `workflow` gem the high-level BPMN support, suspend/resume, parallel instances, etc. This is to avoid messy hacks in the operation itself with `:if`.

### Endpoint

The `trailblazer-endpoint` gem is not finished, yet, and should have more cases covered. It needs users that actively contribute back with their experiences and knowledge.

### Generators

We want generators for Trailblazer, operations, contracts, etc. However, these need to be decoupled from Rails, probably using the `thor` gem and `trailblazer-cells` for rendering files.

https://github.com/trailblazer/trailblazer-rails/pull/45

## Loader

The v1.0 loader will be based on trailblazer-circuit and hence allow to insert additional steps easily.
It will also enforce sorting concepts alphabetically, or in any given order. 

### TODOS

* Allow a `Policy::Result` function or something to interpret the result the way you need it, e.g. by adding custom messages. This would be cool if we had nested pipelines (we have them, but I want to get 2.0 out the door).

### Reform

* Polymorphic forms that can be picked at runtime, depending on the underlying model, or the input
