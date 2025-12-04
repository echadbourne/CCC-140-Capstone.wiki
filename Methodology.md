We will collect and analyze phishing email datasets based on industry, and create a set of guidelines per industry. We will look at the structure and techniques used, for eventual filtering. Final goal will be to create a Google Chrome extension to filter phishing emails based on industry.

## Experimental Environment

A virtual environment with Kali Linux, Windows 10

Below are the tools we may use:

#### Email Analysis:
 - [EML Analyzer](https://eml-analyzer.herokuapp.com/#/): Free tool used for .EML file inspection and extraction, can be used both online and in command line
 - [ThePhish](https://github.com/emalderson/ThePhish): Free python tool which automates the analysis of phishing emails
 - [Strings](https://learn.microsoft.com/en-us/sysinternals/downloads/strings): Microsoft Sysinternal tool which searches files for specific strings

### Industries

Some industries we might focus on researching:
 - Healthcare
 - Finance and Insurance
 - Manufacturing
 - Education - Can use data from Champlain

Helpful Source: [2024 Phishing By Industry Benchmarking Report](https://formits.com/wp-content/uploads/2024/06/2024-Phishing-by-Industry-Benchmarking-Report-EN_US.pdf)

<img width="691" height="531" alt="NetworkDiagram drawio" src="https://github.com/user-attachments/assets/b681f81f-1a67-4761-995f-134082493fc8" />

## Setup

Tools installed on the Kali Linux VM:
- ThePhish
- EML Analyzer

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

We will go through the existing datasets and analyze techniques and structure of phishing emails. Some keywords and notes can be found here:
- [[Email Categories and Analysis]]

Information from these initial analysis can be used to start the framework of the filtering script. Once that is in place, it can be refined.

### Filtering Script

We will build a python script to aid in the categorization and analysis of emails, to better identify phishing emails. The script will parse through the dataset csv files and take any entries that contain the phishing techniques and structure and sort them into new csv files for their specific industries. The script will then print a summary of the results from the filter.
- [[PhishPhilter Documentation]]

### Conclusion of Pt 1

Our initial guidelines will be created here

## Chrome Extension
<img width="615" height="267" alt="Capstone drawio" src="https://github.com/user-attachments/assets/8a774289-3ae6-4fb6-afe0-08919c820348" />

Once we have a reliable filtering script to help identify phishing emails, we can convert it to a Google Chrome Extension for others to use. The extension will parse any emails present on the page and remove the local html code for those phishing emails from the page, essentially hiding or filtering it for the user.