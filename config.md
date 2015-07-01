# Config

Config options can be changed in initializer:

```ruby
# config/initializers/simple_search_filter.rb

SimpleFilter.page_default_param_name = :pg
```

- Default param name for page
Kaminari uses param 'page' by default.

Read more: [pagination](pagination).


- sortable_column_show_arrows
Show arrows for sortable columns.

Read more: [sortable columns](sortable-columns).