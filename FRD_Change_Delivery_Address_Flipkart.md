# FRD: Change Delivery Address After Order (Flipkart)

Created: 1 Dec 2026 | Author: Khushi Singh

## 1. Scope

Flipkart already lets a customer change the delivery address of a placed order, but the option sits behind an unlabelled arrow and the confirmation popup does not show what the change does to the delivery date or price. This change request makes the option visible and safe to use.

**Change request summary**

Customers can change the delivery address from the 'Order Details' page today, but many do not notice the small arrow, so they cancel and reorder instead. This request adds a labelled 'Change' link and shows the updated delivery date and any price change before the customer confirms. It also stops the change when the new pincode is not serviceable or the order is too far along. Requested by the Orders product owner (assumed for this case study). Business benefit: fewer cancel-and-reorder cases, fewer failed deliveries and fewer support contacts about wrong addresses.

**In scope**

- 'Delivery details' section of the 'Order Details' page (address row and name/phone row)

- 'Delivery address' panel, 'Add new address' form and the confirmation popup

- Serviceability check, delivery date and price check for the new address

- Customer, seller and logistics notifications after the change

**Out of scope**

- Changing the address at checkout (already available through the 'Change' button)

- Changing the customer name (not allowed today and stays that way)

- Changing items, quantity or payment mode

- Changing the address after the order is 'Out For Delivery' or 'Delivered'

**How to read section 6:** each requirement is marked **(Existing)** if the behaviour was observed on the live site, or **(New)** if this change request introduces it.

## 2. System(s) Impacted

The change touches the customer screens and five back-end systems, so it needs more than a front-end fix.

| System                                   | Impact                                                                                   |
|------------------------------------------|------------------------------------------------------------------------------------------|
| Flipkart website and mobile app          | New 'Change' link, updated popup and error messages on the 'Order Details' page          |
| Order Management System                  | Stores the new address; checks the order status before every change                      |
| Pincode serviceability service           | Confirms the new pincode can be delivered to, and gives the delivery date                |
| Pricing and fees engine                  | Recalculates delivery charge and fees for the new address                                |
| Payment and refund                       | Handles an extra amount (Cash on Delivery or prepaid) or a refund when the price changes |
| Seller Hub and logistics partner systems | Receive the new address before the shipment is picked up                                 |
| Notification service                     | Sends SMS, email and app notifications after the change                                  |

## 3. Assumption(s)/Dependencies

This FRD rests on one real Cash on Delivery order tested on the website, so these points are assumed until verified.

**Assumptions**

- Only the website flow was tested. The mobile app layout may differ.

- Only a Cash on Delivery order was tested. Prepaid orders may behave differently.

- 'Confirm' was not pressed on the popup, because it would change a real order. The success screen and message were not seen.

- The name/phone row behaviour (add a new number, name cannot be edited) is taken from the author's description. A screenshot is still to be added.

- Order statuses after 'Order Confirmed' are taken from the status timeline: Shipped, Out For Delivery, Delivery.

- Rules for serviceability, price changes and the number of allowed changes are proposals that the business owners must approve.

**Dependencies**

- Pincode serviceability service must return a result for any saved address within the page load time.

- Logistics partner must accept an address update until the shipment is picked up.

- Seller Hub must show the updated address to the seller.

## 4. As-Is Business Process

Today the customer can change the address in five taps, but nothing on the page says the option exists or what it will cost.

1.  The customer opens 'My Account' → 'My Orders' and selects the order. The 'Order Details' page shows the status timeline, 'Delivery details', 'Price details', 'Cancel' and 'Chat with us'.

2.  'Delivery details' has two rows, the address and the name with mobile number. Each row ends with a '\>' arrow and has no 'Change' label.

3.  The customer taps the address row. The 'Delivery address' panel lists the saved addresses, tags the current one 'Currently selected' and offers '+ Add new'.

4.  The customer selects another saved address. A popup titled 'Order will be delivered to this address instead' shows that address with 'Confirm' and a close (X) icon.

5.  The customer taps 'Confirm' and the address changes (assumed, not tested). The popup shows no delivery date, no charge and no serviceability check.

6.  For the phone number, the customer taps the name/phone row and can add a new number. The name cannot be changed.

**Gaps found**

- The option is not obvious, so customers may not use it.

- The new address can change the delivery date (the site showed 6 Dec with no location set and 7 Dec for a Gurugram address).

- The popup does not warn about a non-serviceable pincode or a higher price.

- The popup does not say until when the change is allowed.

## 5. To-Be Business Process

In the To-Be process the customer sees the option, and the system runs three checks before the address changes.

![To-Be flow: 3 checks, 3 stop points](../images/to-be-flow.png)


The link shows only while the order can still change. The new address is checked before the popup, and everything is checked again on 'Confirm' in case the order moved on.

## 6. Requirements

### 6.1 Requirements: 'Order Details' Page

**6.1.1 Display 'Change' Link (New)**

System shall display a 'Change' link on the delivery address row in the 'Delivery details' section, to the left of the '\>' arrow.

**6.1.2 Display 'Change' Link on the Contact Row (New)**

System shall display a 'Change' link on the name and mobile number row in the 'Delivery details' section, to the left of the '\>' arrow.

**6.1.3 Eligibility (New)**

System shall display the 'Change' links only while the order status is 'Order Confirmed'. System shall not display the links or the '\>' arrows when the status is Shipped, Out For Delivery, Delivered, Cancelled or Returned. Packed orders are decided in OQ-1.

**6.1.4 Time Limit Message (New)**

System shall display the message 'You can change the delivery address until your order is shipped.' below the 'Delivery details' heading while the links are displayed.

**6.1.5 'Change' Link and Address Row Navigation (Existing)**

On clicking the 'Change' link or the address row, system shall display the 'Delivery address' panel in the same window.

**6.1.6 Customer Name Is Read-Only (Existing)**

System shall not allow the customer to edit the name shown in the name and mobile number row.

### 6.2 Requirements: 'Delivery address' Panel

**6.2.1 'Delivery address' panel data fields**

System shall display the following data fields on the 'Delivery address' panel:

| Field Name              | Field Type      | Content                                          | Required Field? | Min. Char.   | Max Char.    | Notes                                                                                                                                              |
|-------------------------|-----------------|--------------------------------------------------|-----------------|--------------|--------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| Search                  | Text Box        | Alphanumeric                                     | No              | To be tested | To be tested | Placeholder 'Search by area, street name, PIN code...'. Filters the saved addresses. (Existing)                                                    |
| Saved Addresses         | Selectable list | Address label, name, full address, mobile number | Yes             | N/A          | N/A          | One address must be selected to continue. The current delivery address shows the 'Currently selected' tag and cannot be selected again. (Existing) |
| Currently selected      | Label           | Text                                             | N/A             | N/A          | N/A          | Display only, on the current delivery address. (Existing)                                                                                          |
| Edit                    | Hyperlink       | N/A                                              | N/A             | N/A          | N/A          | Shown on every address except the current one. On click, display the edit address form. (Existing)                                                 |
| \+ Add new              | Hyperlink       | N/A                                              | N/A             | N/A          | N/A          | On click, display the 'Add new address' form in the same window (see 6.4). (Existing)                                                              |
| Not deliverable message | Label           | Text                                             | N/A             | N/A          | N/A          | Display the message from 6.2.3 under the selected address when validation fails. (New)                                                             |
| Close (X)               | Icon Button     | N/A                                              | N/A             | N/A          | N/A          | On click, close the panel and make no change to the order. (Existing)                                                                              |

**6.2.2 Validate Selected Address (New)**

On selecting a saved address other than the current one, system shall perform following validations:

a\. The order status still allows an address change

b\. The selected address has a 10-digit mobile number and a complete address

c\. The pincode of the selected address is serviceable by the logistics partner

d\. The seller can dispatch the item to the pincode

e\. The number of address changes for this order is within the limit (limit set in OQ-5)

f\. The delivery date and the price for the new address are calculated successfully

**6.2.2.1 Validation = Pass**

In the event of passing of all the validations, system shall display the confirmation popup (see 6.3) in the same window.

**6.2.2.2 Validation = Fail**

In the event of the failure of one or more validations, system shall keep the panel open, leave the order address unchanged and display the error message below the selected address.

**6.2.3 Error messages**

| Failed Validation                     | Error Message Displayed                                                                                  |
|---------------------------------------|----------------------------------------------------------------------------------------------------------|
| Order status allows an address change | This order has already been shipped, so the delivery address can no longer be changed.                   |
| Address is complete                   | The mobile number is missing for this address. Please edit the address and add a 10-digit mobile number. |
| Pincode is serviceable                | Delivery is not available at pincode \<PIN\>. Please choose a different address.                         |
| Seller can dispatch to the pincode    | The seller cannot deliver this item to pincode \<PIN\>. Please choose a different address.               |
| Change limit not exceeded             | You have reached the limit of address changes for this order.                                            |
| Delivery date and price calculated    | We could not check this address right now. Please try again.                                             |

### 6.3 Requirements: Confirmation Popup

**6.3.1 Confirmation popup data fields**

System shall display the following data fields on the popup titled 'Order will be delivered to this address instead':

| Field Name            | Field Type  | Content                                | Required Field? | Min. Char. | Max Char. | Notes                                                                                          |
|-----------------------|-------------|----------------------------------------|-----------------|------------|-----------|------------------------------------------------------------------------------------------------|
| New address           | Label       | Address label, full address            | N/A             | N/A        | N/A       | Display only. (Existing)                                                                       |
| Updated delivery date | Label       | Date, format 'Delivery by DD Mon, Day' | N/A             | N/A        | N/A       | Calculated for the new pincode. Display it even when the date is unchanged. (New)              |
| Price change          | Label       | Currency (₹)                           | N/A             | N/A        | N/A       | Display 'No extra charge', or 'Extra charge of ₹X' or 'You save ₹X' for the new address. (New) |
| Confirm               | Hyperlink   | N/A                                    | N/A             | N/A        | N/A       | On click, if validations pass, update the address, else display error message. (Existing)      |
| Close (X)             | Icon Button | N/A                                    | N/A             | N/A        | N/A       | On click, close the popup and make no change to the order. (Existing)                          |

**6.3.2 Price Change Rules (New)**

These rules are proposals and need approval (see OQ-3 and OQ-4).

a\. If the new address has no extra charge, system shall update the address with no change to the total amount.

b\. If the order is Cash on Delivery and the charge increases, system shall add the extra amount to the 'Total amount' payable on delivery after the customer clicks 'Confirm'.

c\. If the order is prepaid and the charge increases, system shall ask the customer to pay the difference online before the address is updated.

d\. If the charge decreases, system shall reduce the Cash on Delivery amount, or refund the difference to the original payment method for a prepaid order.

**6.3.3 Validations on 'Confirm' (New)**

On click of 'Confirm', system shall repeat the validations in 6.2.2 and also check that:

a\. The price and delivery date shown in the popup are still the same

b\. The order status has not changed since the popup opened

**6.3.3.1 Validation = Pass**

In the event of passing of all the validations, system shall update the delivery address of the order, close the popup, show the new address in 'Delivery details', update the delivery date in the status timeline and display the message 'Delivery address updated.'

**6.3.3.2 Validation = Fail**

In the event of the failure of one or more validations, system shall close the popup, leave the order address unchanged and display the error message below.

| Failed Validation                    | Error Message Displayed                                                                      |
|--------------------------------------|----------------------------------------------------------------------------------------------|
| Order status has not changed         | This order has just been shipped, so the delivery address can no longer be changed.          |
| Price and delivery date are the same | The delivery date or charges for this address have changed. Please review and confirm again. |
| Any 6.2.2 validation                 | Same message as in 6.2.3                                                                     |

### 6.4 Requirements: 'Add new address' Form

**6.4.1 'Add new address' form data fields**

System shall display the following data fields on the 'Add new address' form. Character limits marked 'To be tested' must be checked on the live form before sign-off.

| Field Name                     | Field Type                    | Content      | Required Field? | Min. Char.   | Max Char.    | Notes                                                                                                                                                                     |
|--------------------------------|-------------------------------|--------------|-----------------|--------------|--------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Flat, House no., Building name | Text Box                      | Alphanumeric | Yes             | To be tested | To be tested | (Existing)                                                                                                                                                                |
| Area, Sector, Locality         | Text Box with 'Change' button | Alphanumeric | Yes             | To be tested | To be tested | The pincode comes from the locality chosen (to be verified). (Existing)                                                                                                   |
| Full name                      | Text Box                      | Alphabetic   | Yes             | To be tested | To be tested | (Existing)                                                                                                                                                                |
| Mobile number                  | Text Box                      | Numeric      | Yes             | 10           | 10           | (Existing)                                                                                                                                                                |
| Alternate phone                | Text Box                      | Numeric      | No              | To be tested | To be tested | (Existing)                                                                                                                                                                |
| Address type                   | Radio Button                  | Home, Work   | Yes             | N/A          | N/A          | (Existing)                                                                                                                                                                |
| Save address                   | Command Button                | N/A          | N/A             | N/A          | N/A          | On click, if validations pass, save the address and run the validations in 6.2.2 on it, then display the confirmation popup (see 6.3), else display error messages. (New) |
| Close (X)                      | Icon Button                   | N/A          | N/A             | N/A          | N/A          | On click, discard the entered data and return to the 'Delivery address' panel. (Existing)                                                                                 |

**6.4.2 Validations on 'Save address' (Existing, messages to be captured)**

On click of 'Save address', system shall check that all required data is entered and that all entered data is valid. The exact error messages must be copied from the live form. The two standard messages are:

| Failed Validation             | Error Message Displayed                                                             |
|-------------------------------|-------------------------------------------------------------------------------------|
| All required data is entered  | \<Data Field\> is a required field. Please enter a value for \<Data Field\>.        |
| All the entered data is valid | Value for \<Data Field\> is invalid. Please enter a valid value for \<Data Field\>. |

### 6.5 Requirements: Name and Mobile Number Row

**6.5.1 Contact panel (Existing)**

On clicking the 'Change' link or the name and mobile number row, system shall display the saved contact numbers and an 'Add new number' option in the same window.

**6.5.2 Add New Mobile Number (Existing)**

System shall let the customer add a new 10-digit mobile number, and system shall not show a field to edit the name.

**6.5.3 Validations (New)**

On saving a new number, system shall check that the number is entered, numeric and exactly 10 digits. If any check fails, system shall display 'Please enter a valid 10-digit mobile number.' and keep the order contact unchanged.

### 6.6 Requirements: Notifications and Records

**6.6.1 Customer Notification (New)**

After a successful change, system shall send an SMS and an app notification to the customer with the order ID, the new address (house number masked) and the updated delivery date.

**6.6.2 Seller and Logistics Update (New)**

After a successful change, system shall send the new address to the seller and the logistics partner before the shipment is picked up. If the logistics partner rejects the update, system shall restore the previous address and display 'We could not update the address with the courier. Your order will be delivered to the previous address.'

**6.6.3 Notification Failure (New)**

If a notification cannot be sent, system shall keep the address change and retry the notification.

**6.6.4 Change Record (New)**

System shall save the order ID, old address, new address, price change, date and time, and the user for every address change, so customer support can see the history.

### 6.7 Requirements: Cancel and Exit Path

**6.7.1 Exit Without Change (Existing)**

On clicking the close (X) icon on the panel, the form or the popup, system shall discard any unsaved data and show the 'Order Details' page with the address unchanged.

**6.7.2 Other Options Stay Available (Existing)**

When an address change is blocked, system shall keep the 'Cancel' button and the 'Chat with us' link available on the 'Order Details' page, so the customer is never stuck.

## 7. Issues/Open Questions

Twelve questions are open, and OQ-1 to OQ-4 block the requirements in section 6.

| ID    | Question                                                                                                                                          | Why it matters                                                  | Suggested owner                     |
|-------|---------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------|-------------------------------------|
| OQ-1  | Until which order status can the address be changed: 'Order Confirmed' only, or also 'Packed'?                                                    | Decides the eligibility rule in 6.1.3                           | Product owner, logistics            |
| OQ-2  | Should addresses that are not serviceable be greyed out when the panel opens, or only show an error after the customer selects them?              | Changes the panel design and the number of serviceability calls | Product owner, tech lead            |
| OQ-3  | If the new address increases the charge, who pays, and how is it collected for Cash on Delivery and for prepaid orders?                           | Decides rules 6.3.2 b and c                                     | Finance, product owner              |
| OQ-4  | If the new address lowers the charge, is the difference refunded or kept?                                                                         | Decides rule 6.3.2 d                                            | Finance                             |
| OQ-5  | How many times can the address of one order be changed?                                                                                           | Needed for validation 6.2.2 e and misuse control                | Product owner                       |
| OQ-6  | If the new address is in another state, does the order need a different seller, warehouse or tax treatment, and can the seller reject the change? | A cross-state change may break the original fulfilment plan     | Seller operations, finance          |
| OQ-7  | Which mobile number does the courier call after the change: the order's number or the number saved with the new address?                          | A wrong number causes failed delivery                           | Logistics                           |
| OQ-8  | If the new delivery date is later than the first promise, can the customer cancel without a fee?                                                  | Protects the customer and sets the support script               | Product owner, legal                |
| OQ-9  | If the customer edits a saved address that is the current delivery address, does the placed order change too?                                     | Possible silent change of a live order                          | Tech lead                           |
| OQ-10 | What exactly happens after 'Confirm' on the live site (screen, message, timeline update)?                                                         | Not seen, because Confirm was not pressed                       | Author, to verify with a test order |
| OQ-11 | Does the mobile app behave and look the same as the website?                                                                                      | Only the website was tested                                     | Author, to verify                   |
| OQ-12 | Are checks needed against misuse, such as a limit on high-value Cash on Delivery orders or a verification code when the pincode changes city?     | Address change is a known fraud route                           | Risk team                           |
