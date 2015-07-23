# Search by field in another model
If you need to search by a field from another model then you can use option `condition: :custom` and define scope in the main model.


## Example. Search by field in another model

In our example we have orders and products.
An order can have many products, and product belongs to a category.
We want to find orders which has products from a certain category.


Model:
```ruby
```

