Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/store/category`
  * `ItemsIndex`
* `/store/category/:id`
  * `ItemShow`
* `/store/cart/:cartId`
  * `CartItems`
* `/checkout/user`
  * `CheckoutForm`