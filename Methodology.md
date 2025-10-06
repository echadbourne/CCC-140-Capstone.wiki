We will collect and analyze phishing email datasets based on industry, and create a set of guidelines per industry. We will look at the structure and techniques used, in addition to analyzing any malware we come across. We will also create our own dataset of emails targeting a specific industry.

## Experimental Environment

A virtual environment with Kali Linux, Windows 10, and a Firewall

Below are the tools we may use:

Email Analysis:
 - [EML Analyzer](https://eml-analyzer.herokuapp.com/#/): Free tool used for .EML file inspection and extraction, can be used both online and in command line
 - [ThePhish](https://github.com/emalderson/ThePhish): Free python tool which automates the analysis of phishing emails

Malware Analysis:
 - [PEStudio](https://www.winitor.com/download): Free Static Analysis Tool for PE files.
 - [Strings](https://learn.microsoft.com/en-us/sysinternals/downloads/strings): Free tool which extracts strings and text from files.
 - [CAPEV2](https://github.com/kevoreilly/CAPEv2): Free automated sandbox system for capturing and analyzing malware, based on Cuckoo Sandbox.

### Accounts

Two email accounts, one per focused industry (ex banking and healthcare)
 - Email 1 - Industry 1
 - Email 2 - Industry 2

Some industries we might focus on researching:
 - Healthcare
 - Finance and Insurance
 - Manufacturing
 - Education

Helpful Source: [2024 Phishing By Industry Benchmarking Report](https://formits.com/wp-content/uploads/2024/06/2024-Phishing-by-Industry-Benchmarking-Report-EN_US.pdf)

## Setup

We will verify that our virtual environment is properly set up for email and malware analysis

### Initial Analysis

We will go through the existing datasets and analyze techniques and structure of phishing emails

### Malware Analysis

Any malware we come across will be analyzed here

### Conclusion of Pt 1

Our initial guidelines will be created here

## Collecting Our own Dataset

We collect our own dataset and test the guidelines that we created in the last part against a live example, and add, edit, change whatever we need to.
