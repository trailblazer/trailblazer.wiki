# Introduction
Here is a collection of code snippets to solve standard tasks the TRB2 way. These snippets are just one possibility to solve those tasks and are not the one and only source of ultimate wisdom. It is assumed you use explicit-singular style, but snippets could be easily converted.

## New / Create pattern
In TRB2, `New` and `Create` operations shall be implemented as two different operations. To avoid code duplication, `Nested` macro is utilized. Semantically, `New` is just a presentation of the `Create` operation, thus this association is reflected in the following code.

```
# app/concepts/thing/operation/create.rb

class Thing::Create < Trailblazer::Operation # Thing::Create is the "main" operation
    class Present < Trailblazer::Operation   # Thing::Create::Present is the "New" operation
      step Model( ... )
      step Contract::Build()
    end

    step Nested( Present )                   # Utilization of Nested macro to stay DRY
    step Contract::Validate()
    step Contract::Persist()
end
```

Note: If you implement both operations in separate files, e.g. `new.rb` and `create.rb`, and use the `Nested` macro, you may run into loading order issues, because `create.rb` is loaded before `new.rb`. However, I think the presented solution expresses the semantic connection between `New` and `Create` in an acceptable manner.