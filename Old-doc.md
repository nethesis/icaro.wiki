**"Easy and simple HotSpot for small and medium hotels"**

## Scope

## 2 different business models:
#### FREE HOTSPOT
* Users are attracted to your location because of the possibility to connect to internet for free
* Users make login via splash page in a very easy way, at the same time we can use the splash page to show ADs and collect users data (the Wi-Fi network become an effective lead generation system)
* Total control over data and access via DashBoard
* Export data for marketing or use via specific APIs 

#### PAYED HOTSPOT

* The administrator allow only payed authentication methods (e.g. COUPON)
* Users can see the splash page but not connect to internet
* Users can buy a Wi-Fi Coupon (or Voucher)and connect to internet for a certain period of time and with limitations
* Users should chose your connection because of its cost or performances (you should have a good connectivity )
* You can earn money selling Internet access

Our hotspot should support both models.



## Abstract workflow

A Nethesis reseller:

1. installs a new NethSecurity firewall inside the hotel and configures the local chilli instance connected to the wifi network.
2. access my.nethesis.it and goes to "Applications" -> "Hotspot".
3. creates a new Hotspot instance
4. associates one or more server (unities) to the newly created Hotspot instance. The list of selectable unities  displays all servers not associated to any other Hotspot (the list could be filtered by customer)
5. creates administrator access for the instance on hotspot.nethesis.it
6. access on hotspot.nethesis.it with the specific administrator user/pass and generate credentials for other profiles.

## Hotspot manager

The **Hotspot Manager** is  web interface used to configure and manage the Hotspot (actually is _hotspot.nethesis.it_).

3 different profiles can access the hotspot manager, each profile has its own purposes, the hotspot manger must be written with a modular logic so that every profile can access only to sections intended for him.
The 3 profiles are the following:

1. The Reseller
2. The Customer
3. The Desk

**1. The Reseller** 

The vendor (he sells Nethesis solutions)  which installs the physical firewall and creates an Hotspot entity; he can create users for his own Hotspot instances, this is the only one profile that can access also to my.nethesis.it.
The Reseller can see everything on the hotspot manager, he makes the first configuration of the hotspot, choosing the best options for the specific customer.

**Every technical or potentially dangerous configuration must be performed only by the reseller.**  
The reseller create its own access for the specific hotspot on _my.nethesis.it_, after that it will make access on _hotspot.nethesis.it_ and he will create access for other profiles (every hotspot will have only 3 profiles/account).
 
**2. The Customer**

The owner of the hotel or the local person responsible for the service, he doesn't have technical skills but he needs to do some tasks:

* modify the captive portal
* modify ads in the splash page
* check how many users are connectes
* read users statistics
* export reports
* make marketing activities

**3. The Desk**

Is the person at the desk of the hotel, Desk can:
* Create accounts
* See the list of accounts
* See how many accounts are connected and the bandwidth consumption (e.g. slow traffic )

Each profile has his/her own credentials, a profile give different authorizations to the user.

Summarizing:
Desk can see very few things, Customer can see all that Desk see plus more panels, Reseller can see everything.


#### Special Access on hotspot.nethesis.it

Every Nethesis reseller that can access to **my.nethesis.it should make access with the same reseller credentials to hotspot.nethesis.it**, see and manage all the reseller's hotspot instances.  

### Views of hotspot.nethesis.it

List of the views of the control panel with the associated profile (**R**eseller, **C**ustomer, **D**esk)
* DashBoard (**C,D**)
* Account (creation and management)(**C,D**)
* Report and Log (**C**)
* Marketing (**C**)
* Preferences (include captive portal customization) (**C**)
* Admin Prefs (**R**eseller only)


### The Captive Portal
The Captive Portal show a responsive web page to the user, the page must require user credentials if the user isn't already authenticated.
The captive portal can be used to make login but also for showing Ads and give a better image of the hotel/bar.
The Captive portal has the following features:
* it is in-cloud 
* it has to be customizable by the reseller in a simple and effective way, the result should be good looking(e.g. limit the possibilities)
* it must permit to insert ADs or informations (always made by the reseller)
* it must allow to show a _landing page_ , usually used just for Ads prior to go to the login page
* it must allow users to report hotspot problems to the staff (e.g. used in squares without any desk person)       

Landing page:


![landing page](https://nethservice.nethesis.it/nextcloud/index.php/s/PohSiE2E4CuIHRy/download)

Login page:


![login page](https://nethservice.nethesis.it/nextcloud/index.php/s/yFYGzRznxfWFxq1/download)

*** images to show how to do login page 

### Login Methods and type of Accounts

#### Login Methods
voucher (used for security/payment) can be:

 * `none`: hotspot access is free, use one of the auths below to navigate

 * `block`: is used to protectd the access from people outside the company structure, then use one of the auths below to navigate

 * `paid`: the code can be sold from office desk for each user, then use one of the auths below to navigate

Login type after the voucher check:

  * Email
  * SMS   .Make an agreement with an SMS provider (e.g. smshosting.it) to avoid reseller configuration, sell on nethshop bunches of prepaid SMS). smshosting.it has also many marketing services (landing page, SMS campaigns and so on...)  
  * Social (only if voucher are not payed)
    * Facebook
      * Like Gate not mandatory with timeout option (avoid to put like if you waiting for N seconds)
      * FB Checkin
    * Google
    * Instagram
    * Linkedin
    * Twitter

WA Business is coming, it could be an alternative way to make login without pay SMS
Drawback: WA should be permitted without authentication, will they make login to the hotspot?

#### Account type
At the start we just provide these 2 types of accounts:

* an account that have an expiration date 
* an account that have a fixed period of use, starting at the first utilization 

We will implement more types of accounts only if highly requested from resellers, with these 2 types of accounts we cover the 98% of the actual requests.
 
#### Accounts: Various 

If the same hotspot instance is used from more physical unities we should trace to which unity a single account is connected. 

We need to manage also devices that must go to internet but can't do login (e.g. : network devices), probably we need to work on the MAC Address.


### The Dashboard

The dashboard shows informations about the use of the service, it has 3 levels of informations depending on the way used to make login.

1. General data about the use of the service (login and SMS users only)
2. Social network data (when we have login via social network)
3. Data obtained through a questionnaire (mainly hotel use)

#### General data about the use of the service (login and SMS users only)

1. Graph Traffic in the last days
2. Graph of number of customers connected in the last days
3. Graph Customers activated in the last days
4. Table of Currently connected Users (as current)
   * Login, name, last access, duration, IN / OUT traffic

Dashboard General 

![dashboard standard](https://nethservice.nethesis.it/nextcloud/index.php/apps/gallery/s/Lufi0BXZ7tyK3Fe/download)


#### Data obtained from Social profiles
1. Gender
2. Age
3. Nationality
4. Interests
 
DashBoard Social

![Dashboard social](https://nethservice.nethesis.it/nextcloud/index.php/apps/gallery/s/Y5oCqaAsBKmjpAK/download)

![Dashboard social 2](https://nethservice.nethesis.it/nextcloud/index.php/apps/gallery/s/Hgpmr9VT0taRZvY/download)

DashBoard Mockup from Alessia
![Dashboard Alessia](https://nethservice.nethesis.it/nextcloud/index.php/apps/gallery/s/CirSGbudipmIrWk/download)

#### Data obtained through questionnaires
1. Reason of the trip (business, fun, other)
2. Nationality
3. Length of stay
4. Interests
5. Request for feedback on the structure (any problems)
6. Communications via WA Business (future)


### Data export on MailChimp or similar products

* Profile users according to the characteristics
* Export emails only for specific campaigns

* Subset of standardized profiles? (search)


## OTHER **SEPARATE** MODULES TO BE RELEASED IN THE FUTURE

* **Hotel**: integration with management systems -> possible to interface management with hotspots and automatically create login for guests

* **Schools**: various additions particularly useful in case of use in schools (ex: AD integration)


* Marketing.nethesis.it?





## Glossary

### Hotspot

It's an abstract entity which describes how connected users can access the Internet.
Each hotspot can have one or more attached firewall. Multiple firewall attached to same Hotspot share the same users and configuration.

### Captive portal

A responsive web page which is accessed by the customer using a smartphone or a PC, the page must require user credentials if the user isn't already authenticated.

Example: https://nethservice.nethesis.it/nextcloud/index.php/apps/gallery/s/SVvOOQcYMEfvFko

### Unity

A real server (Physical or Virtual) with NethSecurity associated to an Hotspot instance 



## Next steps

1. Define a list of profiles, if possible, define some [personas](https://www.usability.gov/how-to-and-tools/methods/personas.html)
2. Define the Hotspot customer target and its own marketing needings
3. Define a subset of 2 or 3 pages to start the development (probably user creation). For each page write down the list of needed fields and draw a [wireframe](https://en.wikipedia.org/wiki/Website_wireframe)



## Resources

- Mockups: https://nethservice.nethesis.it/nextcloud/index.php/s/V8qmUUEXUk1rEie

### Note
Most of the documentation is written using the *he* pronoun to simplify the construction of sentences.
But the *he* word should be considered genderless, even if many people prefer the [singular they](https://gist.github.com/0xabad1dea/8870b192fd1758743f66)
