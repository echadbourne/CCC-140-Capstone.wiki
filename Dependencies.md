Dependencies required for PhishPhilter:
- Powershell version 7+
- Python 3.14 +
   - pip - included in python
   - pandas
   - os - included in python
   - sys - included in python
- CouchDB

## Powershell

Search for the latest version of Powershell:

`winget search --id Microsoft.PowerShell`

Install Powershell 7:

`winget install --id Microsoft.PowerShell --source winget`

If winget does not work, install via MSI package from [Microsoft](https://learn.microsoft.com/en-us/powershell/scripting/install/install-powershell-on-windows?view=powershell-7.5#install-the-msi-package)

## Python

On Windows:

`winget install -e --id Python.Python.3.14`

You can also install via GUI from https://www.python.org

Once python is installed:

`pip install pandas`

"os" and "sys" should be included in python

## CouchDB

CouchDB is required to complete communication between the Desktop module and the extension.

Download the installation MSI for windows from the [CouchDB website](https://couchdb.apache.org/#download), and change the installation path to have no spaces, in this case to `C:\CouchDB\` as the tutorial suggests.

Installation tutorial: https://docs.couchdb.org/en/stable/install/windows.html

<img width="436" height="342" alt="image" src="https://github.com/user-attachments/assets/2e6cbd0f-d404-4e6e-ac8e-ee5772383dfc" />

The installation wizard has you set an admin username and password so do so, then once finished, navigate to http://127.0.0.1:5984/_utils/# and log in with the previously created username and password.

<img width="884" height="558" alt="image" src="https://github.com/user-attachments/assets/67ff6c6a-bbbd-4573-a095-4e3f4bb6f5a8" />