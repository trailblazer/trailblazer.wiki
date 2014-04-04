* make `::model_name` to `#model_name` in form helpers.

# Persistance

AR models should contain has_many and friends, only. The only public API will be #update_attribute (NO validations, NO callbacks).


# FormBuilder
* detect nested attributes without `respond_to?(:songs_attributes=)`

# URL helpers
* instead of `admin_order_path` and `order_path`, decorate and do `order.path` in both views.
* complain/warn when passing in options (eg format) that doesn't work

# Contracts

* work on making Reform a contract validator, too, and integrate that with disposable/AR.

# Cache
cache keys for controller/cells/data and mechanism to expire them

# Cronjobs/Bg

run separate server instance and trigger via HTTP instead of rails/runner, which always causes trouble (gemsets, ...)