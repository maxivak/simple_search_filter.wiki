#pagination

The gem uses kaminari for pagination.

By default it selects rows for the current page.
```ruby
@items = Product.search_by_filter(@filter)
```
this will return rows for page @filter.page

if your don't want to scope results for the current page, use option :paging=>false:
```ruby
@items = Product.search_by_filter(@filter, {:paging=>false})
```

# param_name
By default, kaminari uses :page for param name.

If you use different param name, then change it in config:
```ruby
# config/initializers/simple_search_filter.rb

SimpleFilter.page_default_param_name = :pg
```
