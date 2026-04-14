# PhishPhilter Capstone - Industry Targeted Phishing Filter
## Capstone Topic Ideas

This topic looks at phishing campaigns and methods targeting specific industries, and was our first choice.
- [Topic 1 - Targeted Phishing Analysis](https://github.com/echadbourne/CCC-140-Capstone/wiki/Topic-1-%E2%80%90-Targeted-Phishing-Analysis)

This topic also focuses on specific industries, but is on risk assessment rather than phishing campaigns.
- [Topic 2 - Industry Specific Risk Assessment](https://github.com/echadbourne/CCC-140-Capstone/wiki/Topic-2-%E2%80%90-Industry-Specific-Risk-Assessment)

## Literature Review

To our knowledge, there is no prior analysis of phishing campaigns based on industry. There have been analysis of specific phishing campaigns, and the various methods used to spread malware and chainmail through email based on political and environmental factors, but not on methods targeting specific industries. Our full literature review can be found below:

#### [[Literature Review]]

## Methodology

We will collect and analyze phishing email datasets based on industry, and create a set of guidelines per industry. We will look at the structure and techniques used, for eventual filtering. Final goal will be to create a Google Chrome extension to filter phishing emails based on industry.

Our experimental environment consists of a Windows 10 VM and a Kali Linux VM. Tools Include:
- ThePhish
- EML Analyzer

Industries we are most focused on include
- Banking/Insurance - Enron Dataset
- Education - Champlain College

More details of the Methodology can be found on the page:

#### [[Methodology]]

> Our methodology changed a bit when we changed scope, this should be accurately reflected

## Other Research and Information

We also tool the time to build up some other resources for ourselves, such as general social engineering methods (often used in phishing emails) and documentation on the tools we used. Those can be found here:

- [[Social Engineering Methods]]
- [[Tools Installation]]

> Originally there were more tools, but we removed the documentation for the tools we are no longer using

## Project Reports

### Semester 1
- [[Semester 1: Project Report 1]] 10/12/25
- [[Semester 1: Project Report 2]] 10/19/25
- [[Semester 1: Project Report 3]] 10/26/25
- [[Semester 1: Project Report 4]] 11/2/25
  - **After this progress report we changed scope**

### Semester 2
- [[Semester 2: Project Report 1]] 01/30/26
- [[Semester 2: Project Report 2]] 02/16/26
- [[Semester 2: Project Report 3]] 03/01/26
- [[Semester 2: Project Report 4]] 03/24/26

## End User Information

In this section are instructions for installation and use of PhishPhilter
- [[Dependencies]] - These are the versions and software needed to make PhishPhilter work
- [Loading an Unpacked Extension](https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world#load-unpacked) - How to load an unpacked extension into Google Chrome
