## Resolved Issues

* Encrypted Password File works
* Powershell successfully calls Python Script
* User Friendly - Added dependencies list and started on tutorial for installing and using the extension
   * This will be improved upon if time allows

## Completing the Loop

Our challenge this cycle is connecting the extension part of this project to the functional parts - the Desktop Module, AKA the Powershell Script (and POP3), and the Python Program. The challenge here is that browser extensions do not have the authority to access or run in parts of the operating system, meaning getting information to and from it is difficult. To address this, we've had to explore a few options on getting information to a place that the extension can access.

Some potential solutions are as follows:

> Note: Viability is a measure of if it is possible to do this option or not, rather than if it is a good idea or the best option

| Viability| Name | Description | Pros | Cons |
| --- | ---| --- | --- | --- |
| x | Google OAuth | Have users sign in with their Google Account and store email information in a sheet in their Google Drive | Secured to the user's account, simple authentication | Uses Google API, which we cannot use as we are not an enterprise |
| ? | Dropbox | Stores user data in dropbox via an application account | Simple | Not very secure, easily compromised |
| ? | Website | Stores user data in an html file on the host machine, extension scrapes page for information | Relatively easy | Not secured, requires the user to install an entire web server on their machine, information is still available on the internet in some way |
| ? | Database | Online SQL or NoSQL Database that stores user information | Easy authentication | More complicated and expensive to host, since it would need to be available via a domain, and potential security issues if credentials were compromised since it would be storing multiple user's data |
| x | Hybrid Database | LevelDB Encrypted Browser Database stored in Dropbox (uses Node.js to add data via Powershell script) | Easy authentication, easy to build into a script, encrypted | Browser databases cannot be edited by Node.js while the browser is open, meaning this option is not viable for an extension which would initiate the script containing Node.js |
| ✓ | Local Database | A local database run on the host machine that stores user email data and is accessible via localhost:port | Authentication isn't an issue since it's local (but is an option), can be run while chrome is open | Requires setting up a database on the host device |

Our original approach was to use Google OAuth so users could just sign into their Google Account and information would be secured there, but upon research, we found that Google OAuth requires the use of the Google API, which one needs access to Google Cloud for. We do not have this access (and we ran into this same issue when we were trying to use the Gmail API) so that was no longer a viable option.

Our next approach was the Hybrid Database, which involves storing information in a Browser Database using Node.js. Unfortunately, Node.js can only be used when the browser is closed, meaning it was not viable to be used in an extension that requires the browser to be open.

Finally, we decided to use the Local Database approach. This requires more research, but we think we will be able to implement this the easiest, and have it running locally on the user's computer, eliminating any authentication and confidentiality concerns with web-hosted information.

> Research and implementation of the Local Database approach is ongoing during this development cycle.

## Updated Milestones

Because we didn't foresee this issue, we needed to re-structure the milestones for the completion of the project. Our new milestones are as follows:

1. Weeks 11-12: Extension is able to initiate and receive information from Desktop Module via chosen method
2. Week 13: Wordbanks of phishing terms, Testing, QoL changes

We also have decided to use the term *Desktop Module* for the "functional" parts of the extension - this includes the Email.ps1 Powershell script, the Pop3 server for the emails, and the PhishPhilter Python program. This is accompanied by the *Extension Module* which is the chrome extension portion, and the *Database* which facilitates communication between the two.

## Installing CouchDB

With our new inclusion of a local database, we decided to install CouchDB on our test system. We chose this Database because it seems very simple and barebones, which is what we want for this extension. We don't need to store huge amounts of data from different sources, just locally store hits from the Desktop Module on the host machine.

To begin with, I downloaded the installation MSI for windows from the [CouchDB website](https://couchdb.apache.org/#download), and changed the installation path to have no spaces, in this case to `C:\CouchDB\` as the tutorial suggests.

Installation tutorial: https://docs.couchdb.org/en/stable/install/windows.html

<img width="436" height="342" alt="image" src="https://github.com/user-attachments/assets/2e6cbd0f-d404-4e6e-ac8e-ee5772383dfc" />

The installation wizard had me set an admin username and password so I did so, then once finished, I navigated to http://127.0.0.1:5984/_utils/# and logged in with the previously created username and password. We are now ready to create a database!

<img width="884" height="558" alt="image" src="https://github.com/user-attachments/assets/67ff6c6a-bbbd-4573-a095-4e3f4bb6f5a8" />


