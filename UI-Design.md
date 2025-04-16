# Vacation Journal

* Enter a year
* Select task > Enter a new trip OR Choose an existing trip
  * Enter a new trip
    * What would you like to do (select from the following options)?
      * 1. Photo Metadata
        * Browsing: C\Users\User\Pictures
        * Select from the available folders:
          * List of folders
            * (After selecting folder) List of photos
              * Enter the name of the photo you would like to view/add: (user input)
                * App displays/extracts metadata (date taken, size, coords, etc.--if available)
                * App displays newly extracted metadata to the user
                * Ask user if they would like to add any notes or tags to this photo? (Y/N): (user input)
                  * Enter notes or tags (separated by underscores?): (user input such as sunset_Aspen_Mount Everest_restaurant_food)
                  * Notify user that the metadata was saved successfully
                    * What would you like to do now (select from the following options)?
                      * Home
                      * Add another photo
      * 2. Notes
        * Enter 'VIEW' to view a list of saved notes OR 'ADD' to add a new note: (user input)
          * VIEW
            * Display list of notes
            * Enter 'SELECT' to select a note from the list or 'SEARCH' to filter the list: (user input)
              * SELECT
                * Enter the name of the note you wish to view/edit: (user input)
                * Display note
                  * Would you like to edit this note? (Y/N)
                    * Y
                      * Would you like to 'ADD' or 'REMOVE' text from this note? (user input)
                        * ADD
                          * What would you like to add? (user input)
                            * Append new text to note
                              * Done adding? (Y/N)
                                * Y
                                  * Display modified note
                                  * What would you like to do now (select from the following options)?
                                    * HOME
                                    * Back to notes list
                                * N
                                  * LOOP back to 'What would you like to add?' until user is done
                        * REMOVE
                          * What would you like to remove (exact text)? (user input)
                            * Remove exact text phrase from note
                              * Done removing? (Y/N)
                                * Y
                                  * Display modified note
                                  * What would you like to do now (select from the following options)?
                                    * HOME
                                    * Back to notes list
                                * N
                                  * Loop back to 'What would you like to remove (exact text)?' until user is done
                    * N
                      * What would you like to do next (select from below)?
                        * HOME
                        * Go back to notes list
              * SEARCH
                * Please enter a tag to filter the notes: (user input)
                  * Filter notes based on tag text
                  * Display filtered notes list
                  * Use function for 'Enter the name of the note you wish to view/edit:' shown above for SELECT option
          * ADD
            * Enter your note: (user input)
              * Would you like to add tags to this note? (Y/N)
                * Y
                  * Add tags (separate by underscores?): (user input such as hiking_restaurant_Italy)
                * N
              * Note Saved!
           * What would you like to do next (select from below)?
             * HOME
             * Go back to Notes
      * 3. Expenses
        * Enter 'VIEW' to view a pre-existing list of expenses OR 'ADD' to add a new expense: (user input)
          * VIEW
            * Display list of expenses
            * Enter the name of the expense you would like to view/edit: (user input)
              * Display expense
              * Would you like to edit this expense? (Y/N)
                * Y
                  * Enter what item you would like to edit (Amount, Currency, Category): (user input)
                    * Enter a new Amount (decimal) OR Currency (USD, EUR, JPY, GBP) OR Category (lodging, transportation, food, activity): (user input)
                      * If Amount or Currency
                        * If Currency is !equal to local currency
                          * Converting to local currency (USD)
                      * Expense updated!
                * N
              * Function: What would you like to do next (select from below)?
                * HOME
                * Go back to Expenses
          * ADD
            * Enter an Amount (decimal): (user input)
              * Is (display Amount) correct? (Y/N)
                * Y
                  * (Exit and move to next item)
                * N
                  * LOOP back to 'Enter an Amount'
            * Enter currency (USD, EUR, GBP, JPY): (user input)
              * You chose (display Currency)
              * If Currency !equal to local Currency
                * Converting to local currency (USD)...
                * Convert Amount to USD
                * Display:
                  * Converted: $(decimal)
            * Enter category (transportation, lodging, food, activity): (user input)
            * Expense saved!
              * Display expense
            * Function for 'What would you like to do next (choose from below)?'
              * HOME
              * Go back to Expenses
      * 4. View Daily Log
        * Display list of daily logs
        * Choose a date to view/edit: (user input)
          * Display daily log
          * What would you like to do next (choose from below)?
            * 1. View notes
              * Display associated notes
            * 2. View expenses
              * Display associated expenses
            * 3. Export
              * Enter the format you would like to export the daily log (TXT or CSV): (user input)
                * Log exported to: C:\Users\User\Documents\DailyLogs\date.txt
            * 4. Return home
  * Choose an existing trip
    * Display list of existing trips
      * Which trip would you like to look at? (user input)
        * What would you like to look at?
          * Photo data
          * Notes
          * Expenses
          * Daily logs
    * Push user to above pages already written out, but filtered based on their trip selection
      * Example: Here's a list of notes/photos/expenses/daily logs from (user's chosen trip)
    * What would you like to do next (select from below):
      * HOME
      * Choose another existing trip
        * LOOP back to 'Display list of existing trips'


