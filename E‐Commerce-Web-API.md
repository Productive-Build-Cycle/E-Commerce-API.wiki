Welcome to the E-Commerce-API wiki!
<html>
<body>
<!--StartFragment--><html><head></head><body><h1>E-Commerce Web API</h1><h2>Project Overview</h2><p><strong>Project Type:</strong> E-Commerce Backend API<br><strong>Technology:</strong> ASP.NET Core Web API</p><h3>Team Members</h3><ul><li><p>Soheil Sadeghi</p></li><li><p>Hossein Abbasian</p></li><li><p>Fatemeh Pourmohammad</p></li></ul><h2>Project Goal</h2><p>The goal of this project is not simply to implement basic CRUD operations.</p><p>The main focus is on:</p><ul><li><p>Business Logic</p></li><li><p>Domain Modeling</p></li><li><p>Real-world e-commerce scenarios</p></li><li><p>Authentication &amp; Authorization</p></li><li><p>Inventory Management</p></li><li><p>Checkout and Order Processing</p></li><li><p>Order Status Management</p></li><li><p>Discounts and Price Calculation</p></li><li><p>Teamwork, Git, and Code Review</p></li></ul><p>The MVP should support a complete and functional purchasing flow, from browsing products to creating and managing an order.</p><hr><h1>P0 — Core MVP</h1><p>P0 features are required for the first usable version of the application.</p><h2>1. User &amp; Identity</h2><h3>Customer</h3><p>Customers should be able to:</p><ul><li><p>Register</p></li><li><p>Log in</p></li><li><p>View their current profile</p></li><li><p>View their own orders</p></li></ul><h3>Admin</h3><p>Admins should be able to:</p><ul><li><p>Log in</p></li><li><p>Access administrative APIs</p></li></ul><h3>Authorization Rules</h3><ul><li><p>Unauthenticated users cannot access protected APIs.</p></li><li><p>Customers can only access their own information and orders.</p></li><li><p>Customers cannot access Admin APIs.</p></li></ul><hr><h2>2. Product &amp; Category</h2><h3>Product</h3><p>Admins can:</p><ul><li><p>Create products</p></li><li><p>Update products</p></li><li><p>Activate/deactivate products</p></li><li><p>View products</p></li></ul><p>Customers can:</p><ul><li><p>View active products</p></li><li><p>View product details</p></li><li><p>Browse products by category</p></li></ul><h3>Category</h3><p>Admins can:</p><ul><li><p>Create categories</p></li><li><p>Update categories</p></li><li><p>Activate/deactivate categories</p></li></ul><h3>Business Rules</h3><ul><li><p>Inactive products cannot be purchased.</p></li><li><p>Products and categories must have a clearly defined relationship.</p></li><li><p>Deleting a product must not break historical order data.</p></li></ul><hr><h2>3. Inventory</h2><p>Inventory management is a core part of the MVP business logic.</p><h3>Features</h3><ul><li><p>View product stock</p></li><li><p>Increase stock as an Admin</p></li><li><p>Decrease stock during the purchasing process</p></li></ul><h3>Business Rules</h3><ul><li><p>Stock cannot become negative.</p></li><li><p>Customers cannot purchase more than the available stock.</p></li><li><p>Stock must be validated again during Checkout.</p></li><li><p>Adding a product to the Cart does <strong>not</strong> reserve stock.</p></li></ul><h3>Example</h3><pre><code class="language-text">Stock = 5

Customer A → Cart = 5
Customer B → Cart = 5

Customer A → Checkout → Success
Stock = 0

Customer B → Checkout → Fail
</code></pre><hr><h2>4. Cart</h2><p>Customers should be able to:</p><ul><li><p>View their Cart</p></li><li><p>Add products to the Cart</p></li><li><p>Update quantities</p></li><li><p>Remove products</p></li><li><p>Clear the Cart</p></li></ul><h3>Business Rules</h3><ul><li><p>Quantity must be greater than zero.</p></li><li><p>The product must exist.</p></li><li><p>The product must be active.</p></li><li><p>A product cannot appear as multiple separate items in the same Cart.</p></li><li><p>Quantity cannot exceed the current stock.</p></li><li><p>Stock must be checked again during Checkout.</p></li></ul><hr><h2>5. Order</h2><h3>Customer</h3><p>Customers can:</p><ul><li><p>Create orders</p></li><li><p>View their own orders</p></li><li><p>View order details</p></li><li><p>Cancel orders when permitted</p></li></ul><h3>Admin</h3><p>Admins can:</p><ul><li><p>View all orders</p></li><li><p>View order details</p></li><li><p>Change order status</p></li><li><p>Cancel orders when permitted</p></li></ul><h3>Order Status</h3><p>The initial order lifecycle is:</p><pre><code class="language-text">Pending
   ↓
Paid
   ↓
Processing
   ↓
Shipped
   ↓
Delivered
</code></pre><p>An order may also be:</p><pre><code class="language-text">Cancelled
</code></pre><p>Order status changes must follow valid state transitions. Invalid transitions must not be allowed.</p><hr><h2>6. OrderItem &amp; Pricing</h2><p>The product price at the time of purchase must be stored in the <code inline="">OrderItem</code>.</p><p>For example:</p><pre><code class="language-text">Product Price:
50,000,000

OrderItem:
UnitPrice = 50,000,000
</code></pre><p>If the product price changes later, historical orders must retain their original price.</p><h3>Price Calculation</h3><pre><code class="language-text">Subtotal
= Sum(UnitPrice × Quantity)

Discount
= Calculated Discount

Final Total
= Subtotal - Discount
</code></pre><p>This ensures that historical order prices remain independent from future product price changes.</p><hr><h2>7. Discount</h2><p>The MVP includes a simple Discount Code system.</p><p>Example:</p><pre><code class="language-text">WELCOME10
10% Discount
</code></pre><p>A discount can contain:</p><ul><li><p>Code</p></li><li><p>Type</p></li><li><p>Value</p></li><li><p>Start Date</p></li><li><p>End Date</p></li><li><p>Minimum Order Amount</p></li><li><p>Maximum Discount Amount</p></li><li><p>Active/Inactive status</p></li></ul><h3>Validation Rules</h3><p>A discount is valid only when:</p><ul><li><p>It is active.</p></li><li><p>Its start date has been reached.</p></li><li><p>Its end date has not passed.</p></li><li><p>The minimum order amount is satisfied.</p></li><li><p>The maximum discount amount is respected.</p></li><li><p>The discount does not make the final order total negative.</p></li></ul><hr><h1>8. Checkout</h1><p>Checkout is the most important business flow in the MVP.</p><p>The complete process should be handled as a single business use case:</p><pre><code class="language-text">Customer
   ↓
Cart
   ↓
Checkout
   ↓
Validate Products
   ↓
Validate Stock
   ↓
Validate Discount
   ↓
Calculate Prices
   ↓
Create Order
   ↓
Decrease Stock
   ↓
Clear Cart
</code></pre><p>The client should not be responsible for manually coordinating these internal operations. Checkout should encapsulate the complete purchasing process.</p><hr><h1>P1 — Important Features</h1><p>P1 features are not required for the initial MVP but should be implemented after P0 is complete.</p><h2>Product Listing Improvements</h2><ul><li><p>Pagination</p></li><li><p>Sorting</p></li><li><p>Filtering</p></li><li><p>Simple product search</p></li><li><p>Category filtering</p></li><li><p>Admin filtering by Active/Inactive status</p></li></ul><h2>Admin Management</h2><p>Improve administrative APIs for:</p><ul><li><p>Product management</p></li><li><p>Category management</p></li><li><p>Inventory management</p></li><li><p>Order viewing and filtering</p></li><li><p>Discount management</p></li></ul><h2>Fake Payment</h2><p>Implement a fake payment system to simulate:</p><pre><code class="language-text">Payment Successful
Payment Failed
</code></pre><p>The purpose is to learn how Payment Flow affects the Order Lifecycle without connecting to a real payment gateway.</p><h2>Improved Order Management</h2><ul><li><p>Filter orders by status</p></li><li><p>Order pagination</p></li><li><p>Order status history</p></li><li><p>Store information about status changes</p></li></ul><h2>Improved Discount Management</h2><ul><li><p>Better discount administration</p></li><li><p>View active and expired discounts</p></li><li><p>Discount filtering</p></li><li><p>More complete discount validation</p></li></ul><hr><h1>Priority Summary</h1>
Priority | Feature
-- | --
P0 | User & Identity
P0 | Product
P0 | Category
P0 | Inventory
P0 | Cart
P0 | Order
P0 | OrderItem & Pricing
P0 | Discount
P0 | Checkout
P1 | Pagination
P1 | Sorting
P1 | Filtering
P1 | Simple Search
P1 | Admin Management Improvements
P1 | Fake Payment
P1 | Improved Order Management
P1 | Improved Discount Management

<hr><h1>MVP Success Scenario</h1><p>The MVP is considered complete when the following end-to-end scenario works correctly:</p><pre><code class="language-text">Admin
  ↓
Create Category
  ↓
Create Product
  ↓
Set Stock
  ↓
Create Discount

Customer
  ↓
Register
  ↓
Login
  ↓
Browse Products
  ↓
Add Product to Cart
  ↓
Update Quantity
  ↓
Apply Discount
  ↓
Checkout
  ↓
Validate Stock
  ↓
Validate Discount
  ↓
Calculate Total
  ↓
Create Order
  ↓
Decrease Stock
  ↓
Clear Cart
  ↓
View Order

Admin
  ↓
View Order
  ↓
Change Order Status
</code></pre><p>If this complete scenario works with clearly defined business rules, the <strong>P0 / MVP can be considered complete</strong>.</p><hr><h1>Scope Principle</h1><blockquote><p><strong>Any feature that is not required for the core purchasing flow must not delay P0.</strong></p></blockquote><p>The project should first deliver a small e-commerce system with correct and well-defined business logic. P1 features can then be added incrementally.</p></body></html><!--EndFragment-->
</body>
</html>