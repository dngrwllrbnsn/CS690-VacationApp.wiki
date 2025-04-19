This documentation is intended to show a person how to run and use the VacationApp application.

## Run the application
* You can follow the steps in the [deployment documentation](https://github.com/dngrwllrbnsn/CS690-VacationApp/wiki/Documentation:-Deployment) to run it in your local.

## Usage
* You will face a menu to select a number of options from (shown in image below):
<br> ![image](https://github.com/user-attachments/assets/172315ea-e60a-40b3-a069-7526cf6ccb7d)
***
### Trip Management
* Select `Trip Management` to access all vacations and their associated details.
  * You may select this if you want to add, remove, or modify vacation records
  * In the `Vacation Management` page, you will face a menu to select different options from--all pertaining to vacation details (see below image):
<br> ![image](https://github.com/user-attachments/assets/28df26dd-1dd4-4f85-aaba-a7d2fea5b7d5)
  * To enter a new vacation, select `Create New Vacation` and follow the prompts to enter the vacation's details on the next page:
<br> ![image](https://github.com/user-attachments/assets/f98cd571-c9cf-4b7b-967b-cb33f7959ea8)
    * The app will always prompt you to decide whether to set a newly entered vacation as the currently active vacation in the app. This means that any other items added (notes, expenses, photos) will default under the umbrella of the currently active vacation unless changed.
  * Once a vacation has been added, the main Vacation Management page will display it in a list format with any other vacations before displaying the menu options:
<br>![image](https://github.com/user-attachments/assets/787be003-eca6-4b4b-ae8a-1725d19fd005)
  * To change which vacation is currently active, select `Select Active Vacation`. Enter the ID of the vacation you would like to set to be currently active.
<br> ![image](https://github.com/user-attachments/assets/49853c3b-6cb8-4da9-84a9-69c068eff292)
    * The newly active vacation will now be reflected in the `Vacation Management` page:
<br> ![image](https://github.com/user-attachments/assets/2953c40b-6cd1-4fd6-81a8-de4a1250c7cd)
  * To edit a vacation's details, select `Edit Vacation` and follow the prompt to input the ID of the vacation you wish to edit. Then make any changes you wish:
<br> ![image](https://github.com/user-attachments/assets/80072807-fc84-4cb6-b14a-34ba510615d8)
 * If you wish to remove a vacation from the list, select `Delete Vacation` and enter the ID of the vacation you wish to remove:
<br>![image](https://github.com/user-attachments/assets/707dc31f-b51b-4993-9968-8f695d36dcd6)

***
### Photos Management
* Select `Photos Management` to access photo metadata. This is where you will be able to add photos pertaining to certain vacations, including accompanying notes and tags to enable searching/filtering when your photos list gets longer. 
  * If there are no vacations already recorded, this page will default to prompting users to input a vacation before attempting to access the `Photos Management` page:
<br> ![image](https://github.com/user-attachments/assets/3807091f-bea1-4e08-9c47-2cdbe579cb4e)
  * Once at least one vacation is stored in the app, you may proceed to photo metadata management (the app header will display the currently active vacation for your reference):
<br> ![image](https://github.com/user-attachments/assets/d89d6541-a749-425f-bee9-23a3c1bd8f12)
  * To add a photo's metadata to the vacation, select `Add Photo`
  * Make sure you know the $${\color{green}full \space path}$$ to any photos you wish to extract metadata from (e.g. - C:\Vacation\photo.jpg)
    * To obtain a photo's path:
      * Open the folder in which your photo is contained
      * Select the photo you wish to extract metadata from (make sure the photo file is highlighted)
<br>![image](https://github.com/user-attachments/assets/85fb7a8c-6047-4dbe-a768-573790db20e0)
      * Select `Copy path` from the `Home` tab of your directory menu
<br>![image](https://github.com/user-attachments/assets/dd23c93c-9003-486f-890a-a0947e65a178)
      * Paste the photo's path into the app's prompt field, hit ENTER and submit any location details/tags you would like (optional)
<br>![image](https://github.com/user-attachments/assets/49d7373b-c479-4042-bd5d-27d1edfdfffd)
  * Just like the `Vacation Management` page, you may also view a list of saved photos to select from by choosing `View Photos`. From there, you may select any photo by its ID, then `Add/Edit Tags`, `Add/Edit Notes`, `Update Location` or `Delete Photo`. Choose any of these prompts to make photo changes.
  * Another feature of `Photos Management` includes searching/filtering your photos list based on different text-based parameters:
    * `Tag`
    * `Location`
    * `Date Range`
    * `Notes`
  * Enter your search parameter:
<br>![image](https://github.com/user-attachments/assets/d162c60a-c699-4ee8-b892-a6a9edae1e51)
  * View your search results:
<br> ![image](https://github.com/user-attachments/assets/c73dcab5-bfe0-402b-a20c-c2ec79c40a4e)
  * To remove a photo, select `View Photos`, then enter the photo ID you wish to view/remove and select `Delete Photo`. You will be prompted to enter 'DELETE' to confirm you wish to remove the photo from your list.
<br>![image](https://github.com/user-attachments/assets/1603e52e-049a-45f5-bebd-a83c7f264d5f)
***
### Managing Expenses
* From the main menu, select `Expense Tracking` to access your vacation expenses. The Expense page will always display the currently active vacation and the running total of expenses as the first items before guiding users to select from the options below:
  * `View All Expenses`
    * This selection will bring you to a page that lists all recorded expenses for the currently active vacation, similar to the lists of photos & vacations on their respective pages.
  * `Add New Expense`
    * To add a new expense for the currently active vacation, simply input the amount of the expense when prompted. You will then be prompted to enter:
      * The currency of the expense (from a limited list of currencies). The app will convert the expense to your preferred currency (you may set your preferred currency in the `Settings` or `Expense` Menus).
      * The category of the expense
      * The description of the expense
      * The date of the expense
<br>![image](https://github.com/user-attachments/assets/d9cd410d-54a3-4fa8-8f17-f1fb31e24cd2)
  * `Expense Summary`
    * You may view an itemized list of the expenses recorded for the currently active vacation in the `Expense Summary` page. You will first be prompted to enter the currency you wish to view the expenses in (the same limited currency list as above) before being brought to the summary.
<br>![image](https://github.com/user-attachments/assets/e4a4600c-ceb7-479b-92c9-a19f62b50bf2)

  * `Set Base Currency`
  * `Back to Main Menu`

***
### Managing Notes
* Select `Notes`
* You may view a list of all notes associated with the currently active vacation by selecting `View All Notes`
<br>![image](https://github.com/user-attachments/assets/34cd43d0-7b5f-402d-812d-1e32dfe80ed4)
* To ADD a new note, select `Create New Note` and enter any note details you would like to include (note title, tags, content). Make sure to follow the prompt's instructions to type "END" on a separate line to indicate you are done composing your note contents!
<br> ![image](https://github.com/user-attachments/assets/b7e55979-4101-4231-b236-fbbe0daf30c0)
* To EDIT/DELETE a note, select `View All Notes`, then enter the ID associated with the note you wish to edit.
  * Select `Edit Note` or `Delete Note`
    * Make any modifications to the note you would like (change the title, tags, content) OR follow the prompts to delete the note
      * Any edits you make will replace the current items in their respective fields
* To FILTER through your notes list so that the app returns only the notes associated with your search text, select `Search Notes`. You will be prompted to:
  * `Search by Text`
    * Enter the text you wish to find from within any note's content and the app will return a list of notes containing your search text 
      * The search is case & word sequence-sensitive (e.g.- a note containing the text "Took a ferry from Northern Ireland to Scotland", searching "a ferry to" or "a Ferry from" WILL NOT provide any search results whereas searching "a ferry from" WILL display this note as a result)
  * `Search by Tag`
    * Entering any tag that you included when composing your notes will return a list of those notes associated with whatever tag you enter in this field 
      * Only one tag may be entered at a time
  * To return to the Notes Menu, select `Back`
***
### Daily Logs
* Selecting `Daily Log` will bring you to a page that displays a list of dates that contain activities associated with your active vacation (up to 10 before the list indicates 'and x more...'). The currently displayed log will default to the most recent date with activities. You may view other dates' logs by selecting either `Previous Day with Activity` or `Next Day with Activity`.
  * The date with $${\color{yellow}*yellow}$$ text is the currently displayed log
<br>![image](https://github.com/user-attachments/assets/4642b631-3f33-4274-9a00-29d319bf1b46)

* To search for a daily log by date, select `Select Date` and input the date you wish to search for
<br>![image](https://github.com/user-attachments/assets/cf99497a-50db-4e7d-b868-077b8a5bacf3)

* You may EDIT daily logs by selecting `Edit Daily Log`
  * Doing this is $${\color{red}NOT}$$ recommended for the following reasons:
    * The custom input will overwrite any details already present in the daily log
    * The app will no longer automate generating a daily log with any activities from the rest of its features for that specific date because it recognizes that you input custom details and will not overwrite those

* You may EXPORT daily logs as .txt or .csv files
  * Select `Export Daily Log` for the currently selected date
  * Select the format you wish to export the file to
<br> ![image](https://github.com/user-attachments/assets/a901e268-5630-4b44-9a4f-45dca52dde46)
  * Input a name for the file or leave the field blank to default to a preset filename
<br> ![image](https://github.com/user-attachments/assets/78314d8f-f282-490d-a3a2-40a1dca7b8ee)
  * Your file will be saved to the directory from which you are running the app
<br> ![image](https://github.com/user-attachments/assets/48c415d5-5860-4186-b660-e0363bc0230c)

***
### App Settings
There are limited selections available in the Settings Menu
* Select `Settings` to be directed to the main Settings Menu
<br>![image](https://github.com/user-attachments/assets/b285e3de-b981-46c8-9ed0-c4535e27f7a3)

* To change the app's default currency, select `Change Default Currency` and enter a currency from the list of available currencies
<br>![image](https://github.com/user-attachments/assets/d965191e-3801-4457-baf7-b6451d1aa56f)
* To enable/disable the auto save feature, select `Toggle Auto Save`. Each time you select this button, the app will toggle between 'Enabled' and 'Disabled'
* If you wish to change the folder in which files are saved (auto-save, standard save upon exiting app, and daily log exporting), select `Change Data Save Path` and enter the full path to the folder you wish to save these items to.
* To revert back to the app's original settings, select `Reset to Defaults`

***
### Exit the App
* Select `Exit` from the main page
  * Upon exiting the app, all of your data will be saved

