Phishing email datasets were collected and analyzed based on industry, and preliminary wordbanks were created for use in filtering emails. Research informed the structuring of the extension while considering security and confidentiality. The final goal of this methodology was to create a Google Chrome extension to scan and filter potential phishing emails and display the results to the user. The extension uses a Powershell script to get the emails via an app password for the user's email account and store them in a CSV file on the user's computer, which is then sent to the Python program to scan and produce a list of "hits." These "hits" are stored in a CouchDB local database, which the extension can read and use to highlight emails in the user's inbox

## Experimental Environment

The experimental environment consisted of a Windows 10 VM, with 2 email accounts signed into it. These were the Bob and Alice accounts, which were used to send testing emails to each other, and to connect to the Powershell script in the extension via an encrypted app password. For privacy and maintaining a clean environment, the email accounts will not be listed here.

### Industries

Some industries we focused on researching:
 - Healthcare
 - Finance and Insurance
 - Manufacturing
 - Education

Helpful Source: [2024 Phishing By Industry Benchmarking Report](https://formits.com/wp-content/uploads/2024/06/2024-Phishing-by-Industry-Benchmarking-Report-EN_US.pdf)


## Setup

Datasets Acquired:
| Dataset | Description
| --- | --- |
| Enron | Emails from the energy company Enron (2005) |
| Ling | Spam and non-spam messages curated from the Linguist List Online |
| SpamAssassin| Spam Email dataset developed by the Apache Software Foundation from 2002 to 2006 |
| CEAS_08 | Spam Email dataset develop for Conference on Email and Anti-Spam (2008) |
| Nazario | Compilation of spam and phishing emails, primarily spam emails  |
| Tanzania | Dataset from a comprehensive study of social engineering vulnerabilities within Tanzanian universities (2024) | 
| Phishing Attack | Dataset created for LLM training, consists of a small and large dataset (2025)| 
| PhishOFE | Dataset consisting of Phishing URLs, with features labelled (2025) |
| StealthPhisher | Consists of legitimate and phishing URLs using the most recent phishing tactics (2025) |


Datasets from: 
* [Phishing Email Dataset (Kaggle.com)](https://www.kaggle.com/datasets/naserabdullahalam/phishing-email-dataset)
* [Assessment of Social Engineering Vulnerabilities in Tanzanian Higher Learning Institutions](https://ieee-dataport.org/documents/assessment-social-engineering-vulnerabilities-tanzanian-higher-learning-institutions)
* [Phishing Attack Dataset](https://ieee-dataport.org/documents/phishing-attack-dataset)
* [PhishOFE Dataset - A Phishing URL Dataset](https://ieee-dataport.org/documents/phishofe-dataset-phishing-url-dataset)
* [StealthPhisher Phishing Attack Dataset](https://ieee-dataport.org/documents/stealthphisher-phishing-attack-dataset)

> These datasets were used to create initial wordbanks for filtering emails based on industry.

### Initial Analysis

We went through the existing datasets and analyze techniques and structure of phishing emails. Some keywords and notes can be found here:
- [[Email Categories and Analysis]]

Information from these initial analysis were be used to start the framework of the filtering script, and later to develop preliminary wordbanks.

### Create Wordbanks

### Create Phishing Emails
Using the wordbanks as a reference, 15 emails styled around different industries will be sent by the bob account to the alice account. 10 of the emails will be benign emails, while the other 5 will be phishing emails containing techniques and phrases mentioned in the wordbanks.

## PhishPhilter.py
The PhishPhilter.py Python script filters the contents of a CSV file by matching the data against strings in a word bank dictionary, and then exports it by default as a JSON object to the local database, however it can also export it as CSV files as well. The script primarily uses the PANDAS python library, which takes data and organizes it into data frames to be manipulated. 

The “get_file” function uses Pandas’ native “read_csv” function to convert the csv file into a dataframe. Given the potentially large amount of emails that an account could have, the dataframe is chunked, allowing for the program to store and later parse the data more efficiently. The “check_extension” function serves to ensure that the file provided to the “get_file” function is a CSV file and prevent any incompatibility errors with the “read_csv” function.

<img width="778" height="302" alt="image" src="https://github.com/user-attachments/assets/186ffa3e-62a0-4952-9814-4cfaaf4c10ad" />

After the file is converted into a dataframe, it must be parsed for the suspicious words found in the word banks. The “check_chunk” function takes the given chunked dataframe and checks each chunk for any of the words found in the given word bank. Before parsing, the function checks whether or not the columns match the given label name, and if not it throws an error and skips the search.

<img width="782" height="142" alt="image" src="https://github.com/user-attachments/assets/c70edc27-5973-45b7-82d7-1958d8f4dadf" />

The script uses wordbanks and labels to identify the suspicious emails within the email dataframes provided to it. To allow for better customization and persistence of this information, the wordbanks and labels are stored in JSON files outside the script. To use these files, the “import_wordbank_json” and “import_labels_json” functions are used to read the JSON files and load them into the local dictionaries in the script. The “export_wordbank_json” and “export_labels_json” are used to export the local dictionaries to the JSON files to save any changes made to them.

<img width="777" height="457" alt="image" src="https://github.com/user-attachments/assets/82e2b106-6fba-466f-acfc-b96db2220fc5" />

The previous functions can work in conjunction with the “import_wordbank” function, which allows for the user to import a new word bank from a text file. 

<img width="773" height="215" alt="image" src="https://github.com/user-attachments/assets/492e740a-97e5-40ad-8fce-d8cc19a5286c" />

Once the dataframe is parsed, the results are exported in two ways. The default option, which uses the “export_phish_db” function, exports the filtered emails to the local CouchDB database as a JSON document. The secondary option, which uses the “export_phish_db” function, exports the data as a CSV file. The second option can only be used through the manual use of the python script.

<img width="1521" height="262" alt="image" src="https://github.com/user-attachments/assets/5a72bc99-13de-493b-a9ce-95220b464d0f" />

The “is_phish” function is the main function of the script and combines all the other functions to perform the complete filtering of the provided file. For each word bank and each label provided, the function creates a dataframe of the provided csv file, parses it for the words in the wordbanks, keeping a counter of the total number of matches, and stores any matching data into an appended temporary list. The list is then exported and the process is repeated until all wordbanks have been checked.

<img width="805" height="621" alt="image" src="https://github.com/user-attachments/assets/54e5d39d-a82b-4fdd-b49d-3544666acc69" />

Lastly, when the script is executed, it will import the wordbanks and labels and run the “is_phish” function to parse whatever file is given as an argument.

<img width="718" height="125" alt="image" src="https://github.com/user-attachments/assets/7cc1f55e-5581-4b07-9cf9-39272135c5f5" />

The python script also contains some extraneous functions, such as “print_summary” and “print_version” which provide some information about the script but does not affect the its main process.


## Email.ps1

### Connecting to OpenPop

The email.ps1 Powershell script facilitates communication between the extension and the Python filtering program, and also gets and stores the user’s emails to be filtered. It does this by using the OpenPop service, a Pop3 service that connects to email servers to fetch emails. This is authenticated by an app password from the user’s Google account.

To open a connection to the server, we need to define the server, which in this case is pop.gmail.com, since we are connecting to a google account. Port 995 is the port used for secure connections to the server, as the server will reject unsecured connections (This is also defined by the “true” value of “enableSSL”). The username is the user’s email address with “recent:” added to the beginning of it. The “recent” tag tells OpenPop to get all of the emails less than 30 days old, even if they had been read before. This allows the script to get emails that have already been used once, so it can continuously filter existing emails.

<img width="706" height="436" alt="Screenshot 2026-04-15 at 1 40 03 PM" src="https://github.com/user-attachments/assets/e312567d-226a-4c58-a1a7-5c419fa5ed24" />

The password is encrypted and placed in a file on the user’s computer. To encrypt the password, we used the following powershell command outside of the script:
```
PS C:\Windows\system32> "[app password]" | ConvertTo-SecureString -AsPlainText -Force | ConvertFrom-SecureString | Out-File "C:\Users\champuser\Desktop\AppPassword.txt"
```

This stores the app password in an encrypted file on the user’s desktop. We can then use that file in the email.ps1 script to securely send the password to the email server for authentication by simply converting it from the secure string.

Finally, now that all of our variables are defined, we can connect to the Gmail OpenPop server and get the emails.

### Get_Email

The Get_Email function gets the emails from the OpenPop server, and stores them in a pscustomobject and later a list. It first gets the amount of messages stored in the server, then loops through them to store their contents in a pscustomobject. It also checks whether the information is stored as HTML or plain text, to make sure it accurately records the emails.

<img width="778" height="564" alt="Screenshot 2026-04-15 at 1 40 32 PM" src="https://github.com/user-attachments/assets/68d318b9-c634-474b-9be8-bcddad088ffc" />

The contents of the pscustomobject are then put into a list, which can be outputted to other formats readable by other portions of the Desktop Module. Later in the script, this function is used to export the emails to a csv file, which is what the PhishPhilter python program is designed to take for scanning.

<img width="479" height="53" alt="Screenshot 2026-04-15 at 1 40 55 PM" src="https://github.com/user-attachments/assets/a0afcf32-278a-47e3-bacc-202ad49034cb" />

Once the emails have been gathered, the script closes the session and clears the cache, then sends the csv file with the emails to phish_philter.py for scanning and eventual results to the user.

<img width="458" height="86" alt="Screenshot 2026-04-15 at 1 41 11 PM" src="https://github.com/user-attachments/assets/ef4b3bee-ceb7-49d6-ac9f-f1d8f6f48713" />

## CouchDB
CouchDB is an Apache database that PhishPhilter uses to locally store the results of the detected suspicious emails and works as a middleman between the detection scripts and the extension. The database is run locally on the default port of 5984 and is configured to allow the extension pull from the database. CouchDB contains two databases: "phishphilter" and "_users". The "phishphilter" database is where the records of the suspicious emails are stored. The PhishPhilter script creates a JSON object containing the detected emails and creates a new document in the database, and then the extension pulls those documents when determing what emails to highlight on the browser. The "_users" database contains the information of all the users, most importantly the "phish" user. This user is a member of the "phishphilter" database and is used to perform all the POST and GET requests to the database. 

### CouchDB Configuration
CouchDB is installed using the [msi file from the Apache website](https://couchdb.apache.org/#download). Run the installer and use the default CouchDB filepath and create and save the admin credentials. Head to CouchDB's filepath and configure the local.ini as seen below.

<img width="530" height="237" alt="image" src="https://github.com/user-attachments/assets/8c4193dd-d35f-40f4-8fce-e5b3cb4cafb8" />

The database is set to localhost to prevent outside requests, and the "require_valid_user" and "WWW-Authenticate" options are set to allow the browser extension to make GET requests to the database, as it gets blocked. Start CouchDB after configuring local.ini and navigate to the admin homepage of http://127.0.0.1:5984/_utils/#. In this menu, create the "phishphilter" database as well as the "phish" user with the default "philter" password. In the settings of the "phishphilter" database, give the "phish" user member permissions to allow it to create new documents and retrieve old documents.

Lastly, browser extensions have built-in protections to prevent them from accessing information outside their space, so CORS needs to be enabled to allow for it to access the database. To enable CORS, in command line use ``curl -X PUT http://admin:password@localhost:5984/_node/_local/_config/cors/origins -d "\"chrome-extension://(PhishPhilter-chrome-id)\"" `` to allow for requests from specifically the PhishPhilter extension.

## Chrome Extension

The chrome extension is the single occupant of the Extension Module, and is the user-facing portion of the project. The extension adds the ability for the user to turn on the extension, which highlights suspicious emails in the user’s inbox. The extension consists of a manifest, a popup script, and a popup html file. The manifest defines the permissions the extension needs to function, as well as the popup script and html that actually allows the user to interact with the extension.

<img width="541" height="274" alt="Screenshot 2026-04-21 at 5 19 03 PM" src="https://github.com/user-attachments/assets/252c3b95-7d20-4772-9eb4-81252398140c" />

We originally were going to use a background service worker to do these things, however in testing we discovered that the background scripts in an extension run too early in the initialization of the webpage to be able to interact with the HTML of the page. Moving this functionality to a popup script eliminates that problem.

The popup script, when run, first gets the last 5 entries from the local database of "hits" and extracts the data, primarily saving the subjects of the emails determined to be suspicious. It then runs the "highlight" function, which compares the subjects of the displayed emails to the subjects of the suspicious emails, and highlights them. The popup script can be turned "on" and "off" via buttons located on the popup.

<img width="830" height="535" alt="Screenshot 2026-04-21 at 5 24 03 PM" src="https://github.com/user-attachments/assets/b1c59a8c-4a69-4922-b61d-85891687e4fa" />

The highlight function gets the elements of the email subjects and rows, and highlights them based on the information from the database. It does this with the use of the “querySelectorAll” javascript function, which allows us to select a specific HTML element to use, and by indicating these elements should only be turned red when the status of the popup is "on." We have two "querySelectorAll" elements in the popup script, one for the email’s row HTML element, which is “.zA” and another for the email subject, which is stored under the “.bog” element.

<img width="706" height="171" alt="Screenshot 2026-04-21 at 5 20 06 PM" src="https://github.com/user-attachments/assets/83916efe-e11f-4301-864d-2dbbe1de7dc7" />


The popup script then uses the subject element to identify which emails need to be highlighted, then highlights the entire row of the email using the email row element.

<img width="783" height="487" alt="image" src="https://github.com/user-attachments/assets/a20edc4d-44d1-4ff0-9903-e6f2ff77e17e" />

