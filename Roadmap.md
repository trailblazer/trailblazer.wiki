## 2.1

### Railway Tracing

After invoking an operation, it's often necessary to know the execution path of the railway and where we jumped to the left track, for example. This is helpful for interpreting the result as well as handling errors within the operation before it terminates.

The API could be as follows.

```ruby
options["trace"].path #=> tracing object to expose path
```

* Allow a `Policy::Result` function or something to interpret the result the way you need it, e.g. by adding custom messages. This would be cool if we had nested pipelines (we have them, but I want to get 2.0 out the door).

### Pipetree

* Mark where pipeline was stopped.