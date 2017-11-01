# Shopping Cart and Payments

The following concerns and classes are provided by the engine:

## Model Concerns:


1. Auth::Shopping::CartConcern

2. Auth::Shopping::CartItemConcern

3. Auth::Shopping::PaymentConcern

4. Auth::Shopping::PayUMoneyConcern

5. Auth::Shopping::ProductConcern
---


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
e-shop
You would combine them all into an order.
Then you would pay for it.
---


## Basic flow of Events:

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
---
