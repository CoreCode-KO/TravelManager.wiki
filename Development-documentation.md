# Development docs

## Dictionary

* **User** - someone with account in the portal
* **Admin** - app management staff member
* **Moderator** - user, who has been granted permission by **Admin**
* **Boss** - user, who owns the **Brand**
* **Manager** - user, who has been granted permission by **Boss** to edit **Brand** or edit/create/delete **Business** and who can grant **Owner** privileges
* **Owner** - user, who owns the **Business**
* **Editor** - user, who has been granted permission by **Owner** to edit **Business Page** or edit/create/delete **Business Events**
* **Business Page** - page presenting business and giving the possibility of interaction
* **Business Events** - events organized by this company
* **Verified Business** - company whose data has been verified
* **Hotel Stars** - the number of stars of the hotel
* **TOS** - Terms of Service, agreement which will contain information about rules and punishments
* **Report** - information that someone thinks that business/event is violating TOS
* **Ban** - punishment for breaking TOS, the Business Page, all events and all accounts associated with it are blocked

***

## ERD

### Diagram

![ERD](https://user-images.githubusercontent.com/78928539/166904081-07e6490e-921e-4ba8-a83d-8796b53d5c8e.png)

### Entities descriptions

****

### Auth

#### Users - account of registered users and their premissions

* email: String - user email
* phone: String - user phone number
* encrypted_password: String - password hash
* first_name: String - User first name
* last_name: String - User last name
* birth_date: Datetime - user's birthrate allowing to validate their age
* created_at: Datetime - date when user registered
* updated_at: Datetime - date when user updated information
* role_id: BigInt - id of role for which user belongs

#### Role - privileges that super users can have

* type: Text - name of role

#### Bans - user punishments for bad behavior

* user_id: BigInt - id of banned user
* reason: Text - reason why user was banned
* created_at: Datetime - date when ban was added

#### Preference - the most important application settings saved by the user

* user_id: BigInt - id of user
* theme_mode: Text - name of mode

#### Favourite - categories selected by the user

* user_id: BigInt - id of user
* category_id: BigInt - id of category

****

### Data

#### Brand - information about brand

* name: Text - brand name
* logo: Image
* phone: String - brand main phone number

#### Management - information about management of the brand

* user_id: BigInt - id of user
* brand_id: BigInt - id of brand
* management_role_id - id of role for which user belongs in brand

#### ManagementRole - privileges that management users can have

* type: Text - name of role

#### Business - information about business

* brand_id: BigInt - id of brand
* name: Text - business name
* phone: String - business main phone number
* country_id: BigInt - id of the country in which the company is registered
* business_code: String - company code assigned by the country in which it is registered
* category_id: BigInt - id of business category

#### Employment - information about employment of the business

* user_id: BigInt - id of user
* business_id: BigInt - id of business
* employment_role_id - id of role for which user belongs in business

#### BusinessRole - privileges that employment users can have

* type: Text - name of role

#### Category - categories of businesses and events

* name: Text - name of categories

#### Countries - list of names countries

* name: Text - name of country
* short_name: Text - short name of country (e.g. PL, EN)

#### BusinessPages - content and informations about business page

* business_id: BigInt - id of business
* title: Text - page title
* cover: Image
* content: JSON - page content (e.g. description, offer, photos)
* geolocation: JSON - location of the business building

#### BusinessEvents - content and informations about an event organized by the business

* business_id: BigInt - id of business
* name: Text - event name
* date: Datetime - date of the event
* cover: Image
* content: JSON - event content (e.g. description, tickets, photos)
* geolocation: JSON - location of the event place
* category_id: BigInt - id of event category

#### Tickets - ticket details

* brand_id: BigInt - id of brand
* ticket_category_id: BigInt - id of ticket category
* about: JSON - detail informations about ticket (e.g. QR code, seat number e.t.c)
* name: Text - ticket name
* price: Number - ticket price
* status_id: BigInt - id of ticket status
* authorizer_id: BigInt - id of ticket authorizer
* created_at: Datetime - date when ticket registered
* edited_at: Datetime - date when ticket updated information

#### TicketsCategory - categories of tickets

* name: Text - name of category

#### Statuses - statuses of tickets

* name: Text - name of status

#### Authorizers - informations about tickets authorizers

* name: Text - name of authorizer
* logo: Image
* about: JSON - detail informations about authorizer

****

## Use Case Diagram



****

## User Stories

### 
