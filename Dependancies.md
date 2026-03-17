Dependancies required for PhishPhilter:
- Powershell version 7+
- Python 3.14 +
   - pip - included in python
   - pandas
   - os - included in python
   - sys - included in python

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
