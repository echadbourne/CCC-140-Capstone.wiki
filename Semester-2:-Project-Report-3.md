## Re-Scoping

Our main goal for this cycle has been getting a Pop3 Server working for use in receiving and analyzing phishing emails. We did have to re-scope a little bit, and instead of using the Gmail API in our extension we decided to instead use a Pop3 server and agent for authenticating and receiving emails. This cuts out the complications with needing to use a Google API, and instead collects and analyzes the emails right on the host computer.

The new workflow of the extension will now look like this:

<img width="631" height="471" alt="PhishPhilterFlow drawio" src="https://github.com/user-attachments/assets/de4d4d04-3941-46f5-95c4-0c16330abafe" />

1. Using the extension, the user will identify an email that they want scanned. The extension points to a Powershell script in it's manifest, so it will run that script.
2. The Powershell script then initializes a Pop3 Server in order to get the email for analysis.
3. Once the contents of the email are acquired, the Powershell script sends it to the PhishPhilter Sorting script, which will scan the email for evidence of malicious terms.
4. Once the email is scanned, the results are sent back to the user for display via the extension.

Essentially, there are 3 main elements. The extension, written in Javascript, the Powershell Script that runs Pop3 authentication server for getting the email, and the PhishPhilter sorter, which is written in Python. These 3 elements work together to get and scan the email for the user.

## Email.ps1

What we have of this script can be found here: [email.ps1](https://github.com/echadbourne/CCC-140-Capstone/blob/main/Desktop-Module/email.ps1)

Since we have the framework for the extension and the beginnings of the PhishPhilter script we spent most of our time working on the email.ps1 script, which is what runs the Pop3 server for getting the email for filtering. This meant getting the OpenPop dll, and setting up the credentials for the script to start the server when it runs, get the email, and export it to a readable format for PhishPhilter to use.

<img width="690" height="385" alt="Screenshot 2026-02-25 at 5 42 17 PM" src="https://github.com/user-attachments/assets/be180b65-4ba0-4319-ab5c-02dbad9e5ccc" />

Here is the beginning of the email.ps1 script, in this screenshot it defines the DLL that we are using to create the server, and defines credentials, a port, and SSL Settings. Then, all of these settings are used to create the authentication server, which we can then use to get the contents of the email.

The documentation we referenced for setting up the Pop3 server: https://deaksoftware.com.au/articles/using_pop3_in_powershell/

### Encrypting the App Password

For credentials we used an app password with a dummy google account. It is not safe to have the app password in plaintext, so to secure it we encrypted it to a file on the local computer:
```
PS C:\Windows\system32> "[app password]" | ConvertTo-SecureString -AsPlainText -Force | ConvertFrom-SecureString | Out-File "C:\Users\champuser\Desktop\AppPassword.txt"
```
- This saves the app password as encrypted text on your host machine

To use it in the script, we just edited the `$password` field to point to the file instead:
```
$password = Get-Content "C:\Users\champuser\Desktop\AppPassword.txt" | ConvertTo-SecureString
```

## Current Issues

These are issues with the email.ps1 script that we need to fix.
- App password only works in plaintext, not encrypted
- Script does not reliably display all emails