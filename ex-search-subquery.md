# Search by field in another model
If you need to search by a field from another model then you can use option `condition: :custom` and define scope in the main model.


## Example. Search by field in another model

In our example we have orders and clients. Client has a city field.
We want to find orders by clients from a certain city.

Model:
```ruby
```

