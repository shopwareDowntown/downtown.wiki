// Portal platform side-project
# Description
Customers can support their local retailers by buying vouchers from them now and redeeming them at a later point in time. This form of support should be made available depending on whether a vendor offers products or services on the portal. If necessary, Shopware could provide support for process-related topics occurring at this stage.
* **Plugin Repository**: [https://github.com/shopware/portal/wiki/Merchant-API](https://github.com/shopware/portal/wiki/Merchant-API)
* **API docs**: [https://github.com/sw-tgs/SwagVoucherFunding/wiki/Voucher-Funding-API](https://github.com/sw-tgs/SwagVoucherFunding/wiki/Voucher-Funding-API)
## Requirements for the Buyers Portal
The following information should be displayed on the different page types:
* Listing
 * Voucher product
* Product detail
 * Voucher details
 * Add to basket button
* user account
 * show vouchers within the order history (including status, value, code and seller)
## Requirements for Merchant Portal and App
For the merchant portal we are going to provide some information via Storefront API (e.g. REST API)
* enable vouchers
* get a list of all sold vouchers
* check if voucher is valid
* get voucher information
* invalidate voucher code