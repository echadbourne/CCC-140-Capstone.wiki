We have collected and analyzed phishing email datasets based on industry, and created preliminary wordbanks for use in filtering emails. Our research informed our structuring of the extension while considering security and confidentiality. The final goal of this methodology was to create a Google Chrome extension to scan and filter potential phishing emails and display the results to the user. The extension uses a Powershell script to get the emails via an app password for the user's email account and store them in a CSV file on the user's computer, which is then sent to the Python program to scan and produce a list of "hits." These "hits" are stored in a CouchDB local database, which the extension can read and use to highlight emails in the user's inbox

## Experimental Environment

Our experimental environment consisted of a Windows 10 VM, with 2 email accounts signed into it. These were the Bob and Alice accounts, which were used to send testing emails to each other, and to connect to the Powershell script in the extension via an encrypted app password. For privacy and maintaining a clean environment, we will not be listing the email accounts here.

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

### Initial Analysis

We went through the existing datasets and analyze techniques and structure of phishing emails. Some keywords and notes can be found here:
- [[Email Categories and Analysis]]

Information from these initial analysis were be used to start the framework of the filtering script, and later to develop preliminary wordbanks.


## PhishPhilter

[]

## Email.ps1

[]

## CouchDB

[]

## Chrome Extension

[]