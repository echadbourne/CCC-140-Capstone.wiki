This cycle has been primarily spent installing and configuring CouchDB, editing the Python program to use the database, and working on the extension. CouchDB installation information can be found in the previous Project Report. The diagram of the extension has been updated to include the database:

<img width="631" height="471" alt="PhishPhilterFlow (1)" src="https://github.com/user-attachments/assets/b03e72c4-b003-4d15-ba99-bb187ecb10fd" />

## PhishPhilter Changes

With PhishPhilter's main functionalities having been compeleted, all that remains is to implement a connection to the local CouchDB database and quality of life changes. 

### CouchDB connection (``export_phish_db``)
The ``export_phish_db`` function is used to take the output of the ``is_phish`` function, remove any duplicates from the dataframe, convert it to UTF-8 json formatting, and then send the json to the CouchDB database using REST API. 

```
def export_phish_db(df):
    df = df.drop_duplicates()
    result = df.reset_index().to_json(force_ascii=False)
    response = requests.post("http://phish:philter@localhost:5984/PhishPhilterDB", data=result.encode('utf-8'), headers={'Content-Type': 'application/json'})
    print(response.json())
```
Below is a screenshot of a test email that was sent to the database:

<img width="462" height="351" alt="image" src="https://github.com/user-attachments/assets/fa79abc8-2e7e-4a2f-b729-0fc6157566dd" />

### Workbank and Label Storage & Modification
The first quality of life change done to the PhishPhilter script is to store the wordbank and label dictionaries in outside json files. This allows for more customization of these dictionaries, with users being able to manually edit the files or use the builtin ``import_wordbank`` function to turn a text file of words into a wordbank.

The ``import_wordbank`` function takes a .txt file and acquires all the words that are separated with a common within the file. It then creates a new dictionary within the wordbanks dictionary to hold the words for the new wordbank. Finally it exports the wordbank to the json file to permanently add it.
```
def import_wordbank(file_path):
  global wordbanks
  if check_extention(file_path, '.txt'):
        with open(file_path, 'r') as file:
            for line in file:
                words = line.strip().split(',')
        for word in words:
            wordbanks[file_path] = {"name": file_path, "counter": 0, "words": words}
        export_wordbank_json()
``` 
The import and export functions for the word bank and label json files use the [json](https://docs.python.org/3/library/json.html) library to dump or load the given files. 
## Extension Progress

### Original Method

> We later moved away from this method due to complications with using a background service worker to do the highlighting. We are now using a content script, scroll to [Content Script](https://github.com/echadbourne/CCC-140-Capstone/wiki/Semester-2:-Project-Report-5#content-script) to learn more.

We decided that the easiest way to make the extension function for the user was to have it toggle on and off, and highlight entries in the user's inbox that match hits for spam in red. Eventually the hits will be determined via comparing the inbox to the database (hosted locally), but for now the primary focus was to get the javascript working enough to do anything at all.

Our `manifest.json` was edited to be the following:
```
{
    "name": "PhishPhilter",
    "description": "Filtering script to detect malicious emails",
    "version": "1.0",
    "manifest_version": 3,
    "permissions": ["storage", "scripting","activeTab"],
    "action": {},
    "background": {
        "service_worker": "scripts/background.js"
    }
}
```
- The main things that needed changing were the permissions, action, and background
    - The permissions allow the extension to interact with the active tab in the browser, run scripts, and access storage
    - The empty action section allows the script to later use the "onClicked" functionality, so when the user clicks the extension icon, the extension does something
   - The background section specifies our background service worker script, which is the part that will compare the inbox to the database of hits, and apply a css stylesheet to highlight specific entries

Next we needed to have functionality in the `background.js` service worker script.
```
chrome.runtime.onInstalled.addListener(() => {
  chrome.action.setBadgeText({
    text: "OFF",
  });
});
```
- This section of code initializes the extension when it is installed, and sets its default state to off

```
const gmail = 'https://mail.google.com/';
```
- This is a variable that contains the domain on which we want the extension to be active. This means it cannot affect any other webpages

```
chrome.action.onClicked.addListener(async (tab) => {
  if (tab.url.startsWith(gmail)) {
    // Retrieve the action badge to check if the extension is 'ON' or 'OFF'
    const prevState = await chrome.action.getBadgeText({ tabId: tab.id });
    // Next state will always be the opposite
    const nextState = prevState === 'ON' ? 'OFF' : 'ON';

    // Set the action badge to the next state
    await chrome.action.setBadgeText({
      tabId: tab.id,
      text: nextState,
    });

    if (nextState === "ON") {
      // Insert the CSS file when the user turns the extension on
      await chrome.scripting.insertCSS({
        files: ["highlight.css"],
        target: { tabId: tab.id },
      });
    } else if (nextState === "OFF") {
      // Remove the CSS file when the user turns the extension off
      await chrome.scripting.removeCSS({
        files: ["highlight.css"],
        target: { tabId: tab.id },
      });
    }
  }
});
```
- This is the main code block of the script. The "onClicked" action is specified, and the first section of code will change the text on the extension icon to on/off depending on what the previous state was
- Then, when the extension is turned "on," a css stylesheet will be applied, and when it is turned off, the stylesheet will be removed

This is what the css stylesheet looks like. It is very bare right now, but all we need it to do is change the background of a row to red.
```
tr.zA\ zE {
  background-color: #db5d5d;
}
```

> NOTE: The CSS Stylesheet part of this project has been removed, as it was unnecessary for the functionality that we were looking for

Currently, all the script does is highlight the first `tr` in the html of the inbox, which happens to be the search bar. Currently our efforts are focused on identifying how we can single out specific rows based on email subject, and how to apply the stylesheet directly to those rows.

<img width="981" height="75" alt="Screenshot 2026-04-02 at 11 56 12 AM" src="https://github.com/user-attachments/assets/5008f433-aa8d-462e-8a15-d1dc84eb2787" />

## Content Script

After discovering that the previous method of highlighting was both complicated and not going to work due to when the script needs to get information, we changed the extension to use a content script that adds a button that highlights the suspicious emails.

We eliminated the stylesheet completely, and are using `[element].style.backgroundColor = "red";` to change the color of the element on the page. This is initiated by a button, which is on the top of the page. We'd like to turn this into a toggle-able popup.

The contents of the content script can be found below. This adds a button at the top of the page, which highlights email elements based on a filter, in this case "IT"
```
const button = document.createElement('button')
button.innerText = 'Highlight Suspicious Emails'
button.id = 'mainButton'
button.addEventListener('click', () => {
  var emailRow = Array.from(document.querySelectorAll(".zA.yO"));
  var subject = Array.from(document.querySelectorAll(".bog"));
  for(i=0; i<emailRow.length; i++) {
    if(subject[i].innerText.includes("IT")) {
      emailRow[i].style.backgroundColor = "red";
    }
  }

})

document.body.appendChild(button);
```
- The script filters the emails by subject (the ".bog" element) and then highlights the entire cell when the subject matches the filter. Currently it filters to *contain* something, but later on when the extension is pulling subjects from the database, it will be matching exactly.