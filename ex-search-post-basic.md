## Example. Search using POST request. Basic example.

- routes
```ruby
resources :products do
  collection do
    post 'search'
   end
```

- controller:
```ruby
search_filter :index, {save_session: true, search_method: :post_and_redirect, url: search_products_url} do
  # define filter
  default_order "created_at", 'desc'

  # fields
  field :title, :string, :text, {def: '', label: ''}
  field :category_id, :int, :hidden, {def: 0, label: ''}
end
```


- view:
```ruby
= inline_simple_search_form_for(@filter)
```
