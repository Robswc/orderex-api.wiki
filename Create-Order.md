Orders are created by the orderex-api with the function `create_order()`.  The Order is then created (as an object) which is then sent to the order queue, which is then executed by the order engine.

# Parameters
The create order function takes the following parameters.

### order_type
The order type is either market, limit or stop.