Trailblazer is for you if models should be simplistic data containers, business happens in separate classes, partials and helpers become object-oriented and predictable, you're never gonna use callbacks, observers, nested_attributes and filters in models but in separate abstraction layers.

**Validation** Data validations happen in `Form` objects or `Contract`s.
**api**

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

```
app
├── concepts
│   ├── comment
│   │   ├── cell.rb
│   │   ├── views
│   │   │   ├── show.haml
│   │   │   ├── list.haml
│   │   ├── form.rb
│   │   ├── form
│   │   │   ├── admin.rb
│   │   ├── twin.rb
│   │   ├── persistance.rb
│   │   ├── representer
```

See what changed 
More efficient commits (..."i was working on the "comments" concept").

```
# Changes to be committed:
#       new file:   app/cells/comment/emoticon_selector.haml
#       new file:   app/cells/comment/fields.haml
#       modified:   app/cells/comment/show.html.haml
#       modified:   app/cells/comment_cell.rb
```

## Views

Named comment.haml since all other content should be rendered with representers. Hence no need for `.html` ending.

## Helpers

We still have helpers. However, they're instance method of a cell.


Not
```ruby
class Comment < ActiveRecord::Base
  include ActionView::Helpers::DateHelper # time_ago_in_words
  attr_accessible :author_attributes, :body, :commentable_id, :commentable_type, :parent_id, :inbox, :subject
  belongs_to :author, :class_name => 'Profile'
  belongs_to :commentable, :polymorphic => true, :counter_cache => true
  belongs_to :parent, :class_name => 'Comment'
  has_one :user, :through => :author
  has_many :flags, :as => :flaggable, :dependent => :destroy
  has_many :likes, :as => :likeable, :dependent => :delete_all
  has_many :readings, :as => :readable, :dependent => :delete_all
  has_many :responses, :class_name => 'Comment', :foreign_key => 'parent_id', :include => :author, :dependent => :delete_all
  accepts_nested_attributes_for :author
  validate :ensure_topic_open, :on => :create, :if => :forum?
  validates :author, :body, :presence => true, :unless => :notification?
  validates :subject, :presence => true, :if => :inbox?
  before_validation :set_commentable, :if => :parent, :on => :create
  after_create :touch_forum, :if => :forum_or_staff_forum?
  after_create :mark_read_by_author, :if => :forum?
  after_create :update_activity, :if => :group?
  after_create :increment_topic_posts_count, :if => :forum?, :unless => :removed?
  after_update :increment_topic_posts_count, :if => [:forum?, :removed_changed?], :unless => :removed?
  after_update :decrement_topic_posts_count, :if => [:forum?, :removed_changed?, :removed?]
  after_update :delete_notifications, :if => [:removed_changed?, :removed?]
  after_destroy :delete_notifications
  after_destroy :decrement_topic_posts_count, :if => :forum?, :unless => :removed?
  delegate :to_s, :to => :summary
  delegate :update_activity, :to => :commentable
  scope :forum, where(:commentable_type => 'Topic')
  scope :inbox, where(:inbox => true)
  scope :list, where(:parent_id => nil, :removed => false).order("comments.created_at desc")
  scope :profile_inbox, lambda { |profile|
    where(:inbox => true, :commentable_type => 'Profile', :commentable_id => profile,
          :removed => false, :removed_by_recipient => false).
    order("comments.`read` asc, comments.created_at desc, comments.id desc")
  }
  scope :not_removed, where(:removed => false)
  class << self
    alias_method :published, :not_removed
  end
  scope :profile, where(:inbox => false)
  scope :read, where(:read => true)
  scope :recent, order('created_at desc')
  scope :roots, where(:parent_id => nil)
  scope :unread, where(:read => false)
```

# Operational Domain Layer

As usual, you're free to design your domain layer as you like. Trailblazer offers you several layers to accomplish your business logic goals with as little code as possible while exposing a minimal API.

The Operational Domain Layer was designed with the conclusion that a system should have well-defined entry points to change state.

This not only reduces code, as your interfaces get reusable for forms, console, tests (e.g. as factories), JSON or XML APIs, and so on. It also makes your API more stable.

Consider the following ActiveRecord domain:

Controller:

```ruby
comment = Comment.new
comment.update_attributes(params[:comment])
comment.author = current_user
comment.save
```

In best case, this code works for both JSON and a form processing request.

This code then gets copied when working on the console (unless refactored into an ugly model method).

You definitely repeat this pattern in a factory

```ruby
Comment.make!(author: current_user)
```

Basically, you're doing the same thing everywhere. This is because of ActiveRecord's API that exposes more than 100 methods per model - which makes it pretty tempting to use them everywhere.

Domain code usually gets encapsulated in an Operation in Trailblazer.

```ruby
Comment::Operation::Create.flow(..)
```

This is reusable everywhere you need this domain concern. Trailblazer gives you basic CRUD Operations for free, you decide what granularity you want for you API.

