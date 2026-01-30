[]

The progress reports will be scrutinized more heavily for grading compared to the progress reports you have submitted in CCC-410. The following criteria will determine your grades (with examples)

i) Proof of work

We have researched and decided to use this tool -> 0pts.

We have installed and tested this tool, here are screenshots: -> 2.5pts

ii) Relevance

We have decided that we needed this tool -> 0 to 0.5pts

We previously listed this tool in our plans, it was planned -> 1pts

iii) Explanation / Details / Documentation

Here is what we did: -> 0 to 0.5pts

Here is what we did: Here is why: Here are the details: -> 1.5pts

## Progress on the filtering function

We have created a piece-by-piece methodology for creating the filtering function, which can be seen below:
* 1: PhishPhilter can read a given csv file
* 2: PhishPhilter can parse the csv file for entries containing a given word
* 3: PhishPhilter can separate these entries into a new dataframe
* 4: PhishPhilter can export this dataframe to a csv file
* 5: PhishPhilter can parse the csv file for entries containing words from multiple different wordbanks
* 6: PhishPhilter can obtain statistical data from the filter process and print it as a report on screen
* 7: PhishPhilter contains input controls, an interactive menu, and supports more filetypes

So far we have managed to complete steps one through four and are currently working on steps five and six. 

### Step 1 - Reading the File and Creating the Dataframe
To allow the script to read data files, we are using the [Pandas](https://pandas.pydata.org/docs/index.html) library in python to turn these files into dataframes, which are similar to spreadsheets. Pandas was used instead of the built-in CSV python library as Pandas has better functionalities for parsing large amounts of data. The ``get_file`` function takes a file as an argument and reads the file in chunks of 1,000 rows, turning it into a dataframe. This is to allow for smoother parsing for larger data files, such as the datasets we will use with tens of thousands of rows. The ``check_extension`` function is used to prevent non-csv files from being input, as different filetypes will cause issues with the program.

<img width="605" height="197" alt="image" src="https://github.com/user-attachments/assets/e3f6ee74-cdfe-4875-a69a-f06d27b76932" />

### Step 2 & 3 - Parsing the Dataframe and Creating a New Filtered Dataframe

We are using Pandas' [concat](https://pandas.pydata.org/docs/reference/api/pandas.concat.html) function to both parse the dataframe and also create a new dataframe with the given entries. The ``check_chunk`` function uses ``concat`` to combine the chunks of the given dataframe and check a column for a given word. In the example shown below, the test datafile has a "Fruit" column, so it is checking that column for any words in a given word bank. In the future once the basic functionality of the script is completed, this will be changed to a more generalized search. The results of the parse will be stored in the ``in_chunk`` dataframe, which is returned by the function. 

<img width="769" height="60" alt="image" src="https://github.com/user-attachments/assets/cd85f68c-2998-42ae-bec8-5011f05cb32d" />

Printing the created dataframe will show the entries and also their row number from the parsed dataframe. The index number is currently enabled for troubleshooting and testing purposes, however in the final product it will use the ``ignore_index`` option so the new dataframe will have independent indexes. 

<img width="279" height="79" alt="image" src="https://github.com/user-attachments/assets/c6c0ada2-5755-404e-bcf5-1df29c5b6a32" />


### Step 4 - Exporting the Dataframe to a New File

The ``export_phish`` function takes the given dataframe and uses its ``to_csv`` object function to export it to a csv file. User input is used to allow for customizable file names. In the future, input sanitation and more filetype support will be implemented. 

<img width="574" height="85" alt="image" src="https://github.com/user-attachments/assets/98e43a99-fb02-465b-8049-4aa15d662d36" />

The screenshot below shows the csv file for the dataframe created in Step 2 and 3. Currently the program creates the file in the working directory, however in the future we hope to implement a typical GUI "save file" function using the [tkinter](https://docs.python.org/3/library/tkinter.html) module or create a specific folder path for all exported files.

<img width="189" height="147" alt="image" src="https://github.com/user-attachments/assets/0d501635-0a61-48c0-9c4c-0a886794da4d" />

### Step 5 - Parsing Multiple Word Banks

The ``is_phish`` function serves as the primary function of the script, combining the previous functions to filter a given dataframe using multiple word banks, export the dataframes into csv files, and print the summary statistics. The script uses nested dictionaries to store the different word banks, which contain their names, a built-in counter for statistic purposes, and the word bank themselves. For each word bank in the dictionary of word banks, the ``is_phish`` function uses the ``check_chunk`` function to check the word bank against the dataframe argument. The word bank's counter is then given a value  equal to the number of entries in the filtered dataframe, before that new dataframe is exported to a CSV file. Currently there is an issue with this function as attempting to concatenate the dataframe multiple times in this fashion creates immense strain on the computer's resources, so we are researching a better method of performing the loop without consuming as many resources. 

<img width="644" height="240" alt="image" src="https://github.com/user-attachments/assets/b0b5d801-3775-49a1-a98d-21bf8b7134a0" />




## Research on creating a Chrome Extension

We also did some research on creating a Chrome Extension, since this knowledge will be later down the line and two people editing the same file is difficult. This involved reading through some of Google's documentation on extensions [here](https://developer.chrome.com/docs/extensions/get-started/) and going through some of the tutorials.

We have decided to work on a Chrome Extension because it's the easiest and most useful final product of our filtering script. The intention is for the extension to identify potential phishing emails based on a known wordbank of malicious words used in targeted campaigns, and either label and organize them into a separate folder for the user to review, or pop up a message explaining why an email has been flagged when a user opens it. 

An important aspect of developing any extension is knowledge on how to load an unpacked extension, which is something that runs locally on the machine and is not in the Chrome Webstore. To do this you do the following:
- Go to the extensions page `chrome://extensions`
- Enable Developer Mode
- Select "Load Unpacked" and select the directory the extension is located in

<img width="1510" height="427" alt="Screenshot 2026-01-27 at 5 33 44 PM" src="https://github.com/user-attachments/assets/fcc7bc8c-8423-489d-9121-bc91c763b0d0" />

This is one of the extensions from a different Chrome Extension tutorial, but it shows us the basic structure of an Extension, which will have a `manifest.json` to identify files used in the extension, like images and scripts, as well as version information and websites the extension will automatically be active on. Here is the file structure and the manifest.json for the "Reading time" extension:

<img width="1036" height="530" alt="Screenshot 2026-01-27 at 5 36 50 PM" src="https://github.com/user-attachments/assets/59b857f1-c1ee-489c-91ce-64593486efe9" />

Here is the tutorial we used for the Reading Time extension: https://developer.chrome.com/docs/extensions/get-started/tutorial/scripts-on-every-tab

Other research done was a preliminary look at using APIs in extensions, the full list of which can be found here: https://developer.chrome.com/docs/extensions/reference/api

[One tutorial in particular](https://developer.chrome.com/docs/extensions/get-started/tutorial/scripts-activetab) introduced us to using our first API, which is the scripting API. In order to use this in an extension, you need to give the extension the permission to use the scripting API in the manifest, by adding this line:
```
    "permissions": ["scripting"],
```

This will likely be very important in the implementation of our extension, since the filtering function is a python script that will need to be used on a particular webpage to work.

Other important elements from this tutorial are using a service worker to monitor browser events in the background, and the "activeTab" permission, which restricts extension functionality to the user's active tab, protecting their other tabs.

We will be continuing to research development of extensions in conjunction with development of the filtering script.
