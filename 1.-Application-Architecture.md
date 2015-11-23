```ruby
module User::NameForm
  include Reform::Schema

  property :user do # make example with inherit: true.
    property :name
    validates :name, presence: true
  end
end

# app/concepts/comment
class Comment < ActiveRecord::Base # this is no requirement at all.
  module Operation
    class Create < Trailblazer::Operation
      extend Flow # optional, gives me automatic validation workflow.
      # include Worker # ::run is background-processable

      class Contract < Trailblazer::Contract
        # include JSON # this should be possible, too, without interference with Contract/Form behaviour.
        include User::NameForm # note how we can re-use schema+validation.

        property :body
        validates :body, presence: true
      end

      def run(params)
        validate(Comment.new, params) do
          # save

          # run additional Operation
          # run service
          # run hooks
        end
      end


      class Form < Reform::Form
        include Schema # you can include a module
      end

      class Form < Contract
        # i'm not sure if i want that to work.
      end


      class JSON < Trailblazer::Operation
        class Contract < Contract # inherit parent's contract.
          include JSON
        end
      end
    end
  end
end
```