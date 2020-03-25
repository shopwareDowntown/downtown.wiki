// Portal platform side-project

Not all suppliers necessarily sell physical goods or products and therefore there should be the possibility to offer other services (e.g. time-based). The goal is to enable customers to book these services (both paid and free of charge) via this platform and to enable the suppliers to manage these bookings.


## Requirements - Buyers portal
**The buyers portal is a standalone website**

The following information should be displayed on the different pages:

- Listing
    - Service provider
- Product detail
    - Service provider
    - Iteration I
         - Just display the information and the customer contacts the merchant on their own
    - Iteration II
         - Call to action button which sends out an email to the merchant
         - Further information in a textfield

## Requirements - Merchant portal
The merchant portal is based on Shopware 6, therefore we're providing a Shopware plugin which provides the information through the Storefront API (e.g. REST API)

- Service
    - Type (Select using checkbox)
        - Webinar
        - Consulting
        - Installationsservice (e.g. Installation of a laundry machine)
    - Selection of contact method
       - Phone
       - Email
    - Name / title (provided by Shopware)
    - Description (provided by Shopware)
    - Defining of a date & time either a single appointment or a collection of multiple appointments for different days
        - Based on date time
    - Price (provided by Shopware) / "Free-of-charge" meeting?

- Service
    - General settings
        - Type
        - Active Flag
        - Name
        - Description
        - Defining of a date & time either a single appointment or a collection of multiple appointments for different days
        - Price
    - Types
         - Webinar
             - (Iteration II) Max amount of attendees (Zoom for example has a limit of 100 attendees)

### Future iterations of the project
The future iterations of the project are based on the iteration III (checkout process) of the main project "portal": 

- Change appointment time on the product detail page
    - this feature is based on delivery scheduling project
- Recurring appointments for Webinars
    - Selecting of certain days of the week as well as start and end times which get generated and provided using the Storefront API
- Generation of the meeting / webinar link using the Zoom API

## Teams

-  Backend -> Repo auf "shopwareLabs"
    - Martina
    - **Sebastian**
    - Krispin
- Frontend -> Repo auf "shopwareLabs"
    - Markus
    - **Stephan**