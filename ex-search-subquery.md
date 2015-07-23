# Search by field in another model
If you need to search by a field from another model then you can use option `condition: :custom` and define scope in the main model.


## Example. Search by field in another model

In our example we have clients, orders and products.
A client can make many orders, and each order can have many products.
We want to search clients and show only clients who bought a certain product.


Model:
```ruby
class Client < ActiveRecord::Base
  has_many :orders

end

```

