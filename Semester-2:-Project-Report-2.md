## PhishPhilter

This cycle's main focus was to troubleshoot an issue we had with trying to use the Pandas ``concat`` function multiple times on the same dataframe. Since the concatenation chunks the dataframe while searching for the necessary words, any further attempts to parse that dataframe would lead to chunking an already chunked dataframe, which consumes unreasonable amounts of memory. To solve this issue, the ```get_file``` function was moved into the main for loop of the ``is_phish`` function, which allows for the dataframe to be reread and reset each run through. As shown in the screenshot below, this change properly fixed the ``is_phish`` function, allowing it to parse the same dataframe against multiple word banks and export any hits found.

<img width="385" height="158" alt="image" src="https://github.com/user-attachments/assets/05a58e33-3339-4a6f-b052-6cc0224e251e" />

The screenshot below shows the three CSV files created when the ``is_phish`` function was run. The files have been properly named after the string the user inputs during the function and also contains the filtered list of entries that corresponded with their word banks.

<img width="652" height="222" alt="image" src="https://github.com/user-attachments/assets/1742ba45-f9f9-4ee8-bc67-7936bdd96368" />

We have also begun working on the ``print_summary`` function, which will print a variety of statistical data and other information upon completion of the ``is_phish`` function. So far the function can print the numerical and statistical split of the number hits between the different word banks, as shown in the screenshot below, however in the future we would like to create a more well structured interface and provide more information regarding the results and word banks.

<img width="324" height="143" alt="image" src="https://github.com/user-attachments/assets/814c042e-87d9-4b28-bd9e-519c947ff0e6" />


## Extension Stuff

This cycle was spent working on getting the framework for our extension ready to go, so we can put in specific things later. This included creating the file structure of the extension, getting the `manifest.json` started, and thinking about applying the lessons learned from the Chrome Extension tutorials to our needs.

We are still working out how the file structure and workflow for the extension will finally look, but we thinking it will look like the following:
- The `manifest.json` will register the scripting and activeTab APIs to be able to interact with the active tab and run scripts in the active tab (this may become irrelevant later with the inclusion of the Gmail API)
- It also registers the "service_worker" `background.js`, which allows us to interact with the mail.google.com domain, to scan and interact with gmail (this may also become irrelevant with the Gmail API, but we wanted to lay the framework anyway). `background.js` also will eventually point to the PhishPhilter script, for eventual filtering.
- Finally, the "action" when the extension button is pressed is to display the "menu.html" file, which will eventually be a menu the user can use to scan an email for malicious words

<img width="550" height="261" alt="Screenshot 2026-02-10 at 5 35 01 PM" src="https://github.com/user-attachments/assets/5c0cffe1-7ec1-4274-b349-57fb91021bcd" />

The file structure currently looks like this:

<img width="194" height="118" alt="Screenshot 2026-02-10 at 5 42 00 PM" src="https://github.com/user-attachments/assets/1cfb0d54-57b5-4b2f-94da-dfad5034a62b" />

A significant challenge we forsee is the use of the Gmail API in our extension. Using the Gmail API requires launching a Google Cloud Project, which we aren't sure we can do with school Google accounts. We need to figure out the best way to go about that without compromising the school in anyway, and since "Cloud" is often associated with external costs, we need to make sure that this can be done without incurring any costs. This is new and unfamiliar territory, and we want to make sure we are on the right path before starting this part.

Gmail API documentation can be found here: https://developers.google.com/workspace/gmail/api/guides
