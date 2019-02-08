### Outline
Our peer to peer residential services application will aim to put individuals and companies providing residential services in contact with home owners who need these services through an easily accessible, mobile application.

Today, majority of residential services are contract based between a company or individual offering the service and the customer. This often limits larger companies from completing one-off services as the price demand is too high, while also limiting individuals and small companies as many potential customers have a contract with larger companies. Customers are also exposed to a minimal subset of all the different sellers who are offering the service. 

### Team members and their roles
* Taewan Kang (Developer)
* Owen Adley (Architect)
* Anushka Paliwal (Project Manager)

### Objectives (benefit to customer, key things to accomplish, criteria for success)
Our application will take down these barriers between buyers and sellers by offering the users a simple UI from which they can select a seller. A user will be able to filter through sellers for a specific service, based off user rating, average price and proximity. Services can be a one time order, or a contracted order. For a one time order, the seller will come to the buyers residence and complete the service, after which the buyer can rate the service provided and leave a review on the sellers page (similar to a uber eats delivery). For a contracted order, a similar process will apply, however buyers can schedule sellers to deliver their service on multiple occasions for a discounted fee.

### Expected/anticipated architecture
    We can have very simple diagram of our system architecture (indicate there's database (postgreSQL?), Web/Mobile (front-end), Back-end)

### Anticipated risks (engineering challenges, etc.)
There could potentially be a risk with safety of both sellers and users as the seller is most likely going into users' properties. A dangerous seller could possibly sabotage user's properties and endanger the user. On the other hand, a user could invite the seller and harm them. To overcome the safety issue, it is necessary to do a background check for both sellers and users. The application could ask them to propose their ID, credit card information, etc.

### Legal and social issues.
Issues with services that require certificates, such as plumbing, certain landscaping (possibly), electrical work. Not following regulations set in place based on geographical areas can lead to legal issues. 
Technological innovation always leads to social, ethical and privacy issues. Social issues can arise due to unsafe situations and exposure to dangerous situations and people. 
Issues with offering insurance packages to users to reduce customer concern and gain trust.

### Initial plans for first release, tool setup, etc.
Our first release will possibly include the following:
* Prototype of simple UI
* Back-end setup with MySQL through PHP
* Some minimal QA setup such as unit tests
* Initial version of Requirements Document