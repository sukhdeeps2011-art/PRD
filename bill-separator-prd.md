# Product Requirements Document: Bill Separator for Food and Drinks

## 1. Overview
A bill separator system for a shop that splits customer orders into:
- Veg food
- Non-veg food
- Drinks

This enables clearer billing, faster kitchen routing, and separate discount/tax handling.

## 2. Objectives
- Automatically separate order items by category
- Generate distinct bill sections or separate bills
- Support veg, non-veg, and drinks categorization rules
- Improve order accuracy and customer transparency

## 3. Users
- Shop owner / manager
- Cashier
- Kitchen staff
- Customers

## 4. Key Features
1. Item categorization
   - Mark each menu item as `Veg`, `Non-Veg`, or `Drink`
   - Support manual override if needed

2. Bill splitting
   - Show separate totals for:
     - Veg food
     - Non-veg food
     - Drinks
   - Optionally print one combined bill with category sections or separate bills for each category

3. Tax and service charge handling
   - Apply tax rules separately per category if required
   - Allow different service charge or rounding settings for each category

4. UI / Printing
   - Bill layout with clear headers
   - Labels: “Veg Food”, “Non-Veg Food”, “Drinks”
   - Option to print separate slips for kitchen and bar

5. Reporting
   - Daily totals by category
   - Sales summary for veg / non-veg / drinks
   - Category-level performance reporting

## 5. User Stories
- As a cashier, I want the system to split the order into veg, non-veg, and drinks so I can print a clear bill.
- As kitchen staff, I want separate slips for veg and non-veg items to avoid cross-contamination.
- As an owner, I want category reports so I can analyze food vs drink revenue.

## 6. Functional Requirements
- The system must identify the category for every menu item.
- The system must calculate separate subtotals for veg food, non-veg food, and drinks.
- The system must display category totals on the bill.
- The system must allow printing or exporting separated bill sections.
- The system must support combined bill output with distinct category sections.

## 7. Non-Functional Requirements
- Easy to use for cashiers
- Fast bill generation
- Clear category labeling to prevent confusion
- Compatible with existing POS and billing printers if connected

## 8. Acceptance Criteria
- Given an order with veg, non-veg, and drinks items, the bill shows three labeled sections with correct totals.
- Given a request for separate bills, the system prints separate veg, non-veg, and drink receipts.
- Given category reporting, daily sales totals are available for each category.

## 9. Notes
- This PRD is intended to guide implementation of a bill separator feature for food and drinks in a shop billing system.
- Additional business rules may be added for discounts, combo pricing, or full bill splitting behavior.
