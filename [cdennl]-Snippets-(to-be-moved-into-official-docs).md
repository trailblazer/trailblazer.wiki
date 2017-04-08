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

**Note:** If you implement both operations in separate files, e.g. `new.rb` and `create.rb`, and use the `Nested` macro, you may run into loading order issues, because `create.rb` is loaded before `new.rb`. However, I think the presented solution expresses the semantic connection between `New` and `Create` in an acceptable manner.

## Database transactions
`Wrap` and `Rescue` can be combined to implement a database transaction block with rollback functionality.

```
# app/lib/my_app/default_transaction.rb

class MyApp::DefaultTransaction
    extend Uber::Callable

    def self.call( * )
      Sequel::Model.db.transaction( isolation: :committed, rollback: :reraise ) do
        yield
      end
    end
end

# app/concepts/thing/operation/transaction_operation.rb

class Thing::TransactionalOperation < Trailblazer::Operation
    step Rescue( Sequel::Rollback ) {               # Rollback exception is catched, thus this step will deviate to the left
      step Wrap( MyApp::DefaultTransaction ) {      # Wrap code in transaction block
        step :do_something
        step :do_some_other_thing

        failure -> ( * ) { raise Sequel::Rollback } # If anything goes wrong, the db transaction shall be rolled back
      }
    }

    failure :handle_failed_transaction              # Rescue block deviated to the left
end
```