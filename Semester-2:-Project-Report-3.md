## Re-Scoping

Our main goal for this cycle has been getting a Pop3 Server working for use in receiving and analyzing phishing emails. We did have to re-scope a little bit, and instead of using the Gmail API in our extension we decided to instead use a Pop3 server and agent for authenticating and receiving emails. This cuts out the complications with needing to use a Google API, and instead collects and analyzes the emails right on the host computer.

The new workflow of the extension will now look like this:

<img width="631" height="471" alt="PhishPhilterFlow drawio" src="https://github.com/user-attachments/assets/de4d4d04-3941-46f5-95c4-0c16330abafe" />

1. Using the extension, the user will identify an email that they want scanned. The extension points to a Powershell script in it's manifest, so it will run that script.
2. The Powershell script then initializes a Pop3 Server in order to get the email for analysis.
3. Once the contents of the email are acquired, the Powershell script sends it to the PhishPhilter Sorting script, which will scan the email for evidence of malicious terms.
4. Once the email is scanned, the results are sent back to the user for display via the extension.

Essentially, there are 3 main elements. The extension, written in Javascript, the Powershell Script that runs Pop3 authentication server for getting the email, and the PhishPhilter sorter, which is written in Python. These 3 elements work together to get and scan the email for the user.


