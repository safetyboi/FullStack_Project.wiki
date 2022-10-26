## HTML
* ```GET /``` - ```StaticPagesController#root```

## API Endpoints

### ```users```

* ``` GET /api/users/:id``` -returns order history associated with wildcard
* ``` POST /api/users``` -sign up

### ```session```

* ``` POST /api/session``` -login
* ``` DELETE /api/session``` -logout

### ```donuts```

* ``` GET /api/donuts``` -return all donuts
* ``` GET /api/donuts/:id``` -return donut matching wildcard

### ```cart_items```

* ``` GET /api/cart_items``` -return all cart items
* ``` POST /api/cart_items``` -add an item to the cart
* ``` PATCH /api/cart_items/:id``` -increase/decrease the quantity of the cart item specified by the wildcard
* ``` DELETE /api/cart_items/:id``` -remove an item from the cart

