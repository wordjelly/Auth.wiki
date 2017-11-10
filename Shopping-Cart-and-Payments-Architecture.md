# Shopping Cart and Payments

The following concerns and classes are provided by the engine:

## Model Concerns:


1. Auth::Shopping::CartConcern

2. Auth::Shopping::CartItemConcern

3. Auth::Shopping::PaymentConcern

4. Auth::Shopping::PayUMoneyConcern

5. Auth::Shopping::ProductConcern



## Controller Concerns::


1. Auth::Shopping::CartControllerConcern

2. Auth::Shopping::CartItemControllerConcern

3. Auth::Shopping::PaymentControllerConcern
---


## How It Works::

__Cart Item__ ->  Anything that can be bought.

__Cart__ -> Many Cart Item's grouped together.

__Payment__ -> A given Cart can accept any number
of payment objects.

For eg. if you decided to purchase 5 things from the 
e-shop You would combine them all into an order.
Then you would pay for it.

1. When you want to add an item to your 'cart', you 
   create a new CartItem object.

2. The user should be presented an option to 'finalize' his orders.
   This option basically calls #create on the CartControllerConcern.
   This creates a new 'Cart' with the cart items that are passed into 
   the request. 

3. Cart items can be further added or removed from a cart by calling
   #update on the CartControllerConcern.

4. You can see all cart_items that have not yet been added to any
   Cart by calling #index on the CartItemControllerConcern.

5. Once a cart item is added to a Cart, it is no longer listed in
   #index on the CartItemControllerConcern.

6. You can make a payment to the cart by calling #create on the payments controller.

7. Payment validates for the presence of cart_id, payment_type, amount, resource_class and resource_id. Of these only cart_id, payment_type and amount are permitted to be sent in by the controller. The other two are assigned internally in the controller create action.

8. Order of callbacks in the payment concern:

    1. before_save : it is called before_create or before_update. 
       In this callback an attr_accessor called "cart" is set on the payment. This is the cart which the payment is being made to. After setting the cart, it also calls "prepare_cart", on the cart instance.
    2. Prepare_cart : This function is defined in the CartConcern. It does the following:
        1. **find_cart_items** : Refers to array of all items in the cart. Sets them as an array attr_accessor on the cart called "cart_items".
        2. **set_cart_price** : Refers to the total price of all items in the cart.
Adds the prices of all the cart_items set above and totals them, and sets them on an attr_accessor called "cart_price".
        3. **set_cart_payments**: Refers to array of all payments made to this cart.
Takes all the payments that have this cart_id on them, and sets them as an array attr_accessor called "cart_payments". This will include the current payment if this is an update action, and will not include the current payment if this is a create action.
        4. **set_cart_paid_amount**: Refers to the total of all payments *successfully* made to this cart.
This is calculated by taking all the payments made to the cart(set above) and then adding their amounts. It simultaneously also sets the cart_credit to the same amount. Basically the credit is initially all the money paid into the cart.
        5. **set_cart_pending_balance**: Refers to how much money the customer owes the cart. It basically subtracts from the cart_price the cart_paid_amount.

So at the end of prepare_cart we have set all the above as accessors on the cart. The cart_credit and cart_total_paid amount are the same and equal to the sum of all successfull payments on the cart.


9. Before saving the payment, it will call a callback -> specific for the payment type.

10. While the payment is being created, only callbacks for cash, cheque and card 
    are called.
    Callback for gateway is not called. Callback for gateway is called only on
    payment #update

11. Gateway is handled like this , because usually gateway's have a 
    callback step from the gateway page.

12. For gateway the flow is : payment #create -> payment #show -> redirect to gateway page
    -> gateway page redirects on payment complete to payment #update -> do gateway callback
    to check if the payment was valid.

13. Payment has three statuses : success, failure or pending. Whenever a payment callback is successfull,
    it updates the payment status to success. Otherwise to failure.

14. When the payment_status changes, it triggers a callback to decide how many of the items,
    in the cart can be considered as to have been paid.

15. The callback takes all successfull payments, adds them up , and then sequentially debits 
    the value of each cart_item from the total. If a cart item is considered as payed for,
    then it sets the item as accepted.