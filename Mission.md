* Software is about structure. Rails gives you a basic convention but not any structure. Code usually goes to the three "MVC" assets.
* Build software "concept-oriented" instead of designing code around database tables. This is reflected in the optional new file layout, class names, etc.
* The database is a data store, nothing more. The real business happens in dedicated layers for that. Trailblazer drives you away from the database, leaving ActiveRecord models stupid data structures with associations.

* Rails is slow. Only use components you really need for different contexts.
