---
name: create a product in the catalog
about: Describe this issue tempNeed the ability to create a product in the catalog.late's
  purpose here.
title: ''
labels: ''
assignees: ''

---

As a Shopper, I need to retrieve a product from the catalog so that I can see its details before making a purchase decision.

Details & Assumptions

Product is retrieved using ID or SKU.
Only “active” products are visible to shoppers.
Caching is used for performance.

Acceptance Criteria

Valid ID → return complete product details (price, category, images, rating, etc.).
Invalid ID → return 404 Not Found.
