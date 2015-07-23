# Search by field in another model
If you need to search by a field from another model then you can use option `condition: :custom` and define scope in the main model.


## Example. Search by field in another model

In our example we have orders and clients. Client has a city field of type string.
We want to find orders by clients from a certain city.

Models:
```ruby
# app/models/order.rb

class Order < ActiveRecord::Base
  belongs_to :client

end

```

```ruby

# app/models/client.rb

class Client < ActiveRecord::Base
  has_many :orders

end

```