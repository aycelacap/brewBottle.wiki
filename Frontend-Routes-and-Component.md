Our components are organized as follows:
* `Root`
  * `App`
    * `NavBar`
    * (main component goes here)
    * `Footer`

The following routes, defined in `App`, will render components `NavBar` and `Footer`.

* `/`
  * `Splash`
* `/login/:id`
  * `SessionForm`
* `/signup`
  * `SessionForm`
* `/store/category`
  * `ItemsIndex`
* `/store/item_name/:id`
  * `ItemShow`
* `/CartItemsShow/user/:id`
  * `CartItems`
* `/checkout`
  * `CheckoutForm`