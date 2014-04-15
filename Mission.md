* Software is about structure. Rails gives you a basic convention but not any structure. Code usually goes to the three "MVC" assets.
* Build software "concept-oriented" instead of designing code around database tables. This is reflected in the optional new file layout, class names, etc.
* Concepts will also help you find related assets and code. Rails was intended to provide that but failed by design.
* The database is a data store, nothing more. The real business happens in dedicated layers for that. Trailblazer drives you away from the database, leaving ActiveRecord models stupid data structures with associations.

* As it runs on top of Rails, you're free to choose where and how much "trailblazer" you want. You can always fallback to "the Rails way".
* Rails is slow. Only use components you really need for different contexts.

Not:
```ruby
class Wallpaper < ActiveRecord::Base
  attr_accessor :source_url
  belongs_to :source, :polymorphic => true
  has_many :versions, :class_name => 'WallpaperVersion', :dependent => :destroy, :order => 'width, height'
  accepts_nested_attributes_for :versions, :allow_destroy => true, :reject_if => :all_blank
  validates :source, :presence => true
  has_attached_file :original, :styles => {:thumb => '360x240#'}
  validates_attachment_presence :original
  validates_attachment_content_type :original, :content_type => %r(image/jpe?g)
  before_validation :set_source
  after_validation :copy_errors
  delegate :to_s, :to => :source
```


## File Structure

See what changed 
More efficient commits (..."i was working on the "comments" concept").

```
# Changes to be committed:
#       new file:   app/cells/comment/emoticon_selector.haml
#       new file:   app/cells/comment/fields.haml
#       modified:   app/cells/comment/show.html.haml
#       modified:   app/cells/comment_cell.rb
```

## Helpers

We still have helpers. However, they're instance method of a cell.