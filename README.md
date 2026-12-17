# SHOPIFY-NOTES
### Important in Shopify
Register Business
```
- When Registering this includes your Payment Processor (They have same requirements).
- If you want Global Accepted Currency, you need USD as main currency and LLC for virtual company in other Country.
```
Register to supported Payment Processor in your Country that support Shopify Payout
```
- This is where your Profit in Shopify will received.
- This requires Business Registration w/o this your store will get closed.
```
As much as possible the supported Payment Processor support Banking in your Country
```
This is to fix Received Payment issues, Customer Refund issue and Fraudulent issues.
```
Banks or Payment Processor handle Payment Transaction
```
- If customer report a Credit/Debit Card refund, Banks decide if it should be refunded or not.
- As a Store Owner you can request Dispute if it should be refunded or not.
You should provide evidence (Delivery, Tracking, Chat, Payment).
- Usually Banks favor in Customer side so some Store Owner they Widthraw the Payout as early as possible to prevent deduction.
```
Payments
```
- Payment Providers: Providers that enable you to accept payment methods at a rate set by the third-party.
  - This where Credit Cards input in your Shopify Checkout (Takenote: Basic shopify doesn't have access to checkout.liquid file. Its not your responsiblity.).
- More ways to pay: Offer methods processed offsite or through custom checkout integrations.
  - External Credit Card input.
- Manual payment methods: Accept payments outside your online store, like bank deposits or cash on delivery.
  - Banks Cheque and Cash On Delivery.
```
Store: Payment Capture
```
1. Capture payment when an order is placed.
2. Authorize payment at checkout and capture once the entire order is fulfilled.
3. Authorize payment at checkout and capture manually.
Note: Credit/Debit Cards Windows
- The Credit/Debit Cards have called Windows (3 - 7 days or more) the FUNDS is Held before you accept the payment.
- The Funds are Held but not yet transferred to your payment processor account.
- This is also the way to validate if there is existing Funds to the card holder.
```
```
Beware on just accepting Payments, some Payments are Fraudulent that:
- They want to purchase the Item then when they Received it they will issue a Refund.
- Fraudsters target small amount Items (Wrongly Priced Items).
```
Currency
```
- Same with your Payment Processor
- Same with your Bank
- Same with your Store main Currency
- Same with your Country Currency
```
When Payment Mode is on Test
```
- It will accept orders and proceed to fulfillment.
- Careful: If integrated to Fulfillment Platform, it will accept order and proceed if you accept it in Fulfillment Platform.
- Careful: You should only use Test Payment Mode in testing phase not production. It can be source of hacking.
```
### Transfer Ownership
```
Transferring ownership will transfer also the whole database to the new owner.
```
<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/shopify-transfer-ownership.png" height="600" width="600" />

### Allow Dev Access to Shopify (Request Collaborators on Store Owner)
Settings -> Users and permissions -> Add Staff
```
- Add first_name, last_name and email of developer
- Select permissions
```
<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/users-permissions.png" height="600" width="600"/>

### Adding Metafields
Settings -> Metafield and metaobjects
```
This is an extra field in the Product where after you add a Product.
```
<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/metafields-metaobjects.png" height="600" width="600">
  
### Adding Variants 
<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/product-variants.png" height="600" width="600"/>

### Change Domains
<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/domains.png" height="600" width="600" />

### Dev Dashboard
<image src="https://github.com/pollyolly/SHOPIFY-NOTES/blob/main/dev-dashboard.png" height="600" width="600" />

### Resource Link

[Shopify Theme Development](https://medium.com/@johnmark_76235/shopify-theme-development-in-m1-99667d161098)

[Shopify API](https://shopify.dev/docs/api/shopifyql) - creating api for analytics

[Shopify Backup and Duplicate](https://help.shopify.com/en/manual/shopify-admin/duplicate-store?utm_campaign=social_care&utm_medium=community&utm_source=social)
