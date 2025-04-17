# Vacation Journal

***

## Main Menu
1. Select/Manage Vacations
2. Photos Management
3. Expense Tracking
4. Notes
5. Daily Logs
6. Settings
7. Exit

Enter an option (1-7): ____

***

## Vacation Management
Current vacation: (display current vacation) [trip dates]

All vacations:
List of trips in the format:
<br> ID | Name | Destination | Dates (e.g.- 001 | Spring Break 2025 | Venice, Italy | Mar 24-31, 2025)

1. Select current vacation
2. Create new vacation
3. Edit vacation details
4. Delete vacation
5. Back to main menu

Enter an option (1-5): ____

### Create new vacation
* Vacation Name: ____
* Destination: ____
* Start Date (MM-DD-YYYY): ____
* End Date (MM-DD-YYYY): ____
* Notes (optional): ____

Creating vacation...
<br>Vacation "(name)" saved successfully!
<br>Set as active vacation? (Y/N): ____

Vacation "(name)" is now active

Press any key to return to Vacation Management

### Select Active Vacation
Enter vacation ID: ____

Vacation "(name)" is now active
<br>All operations will apply to this vacation until active vacation is changed

Press any key to return to Vacation Management

***

## Photos Management (UC1)
1. View photos list
2. Add photo metadata
3. Add notes/tags to a photo
4. Search photos
5. Filter photos
6. Back to main menu

Enter an option (1-6): ____

### View Photos List
List of photos in format: 
<br> ID | Date | Location | Tags | Notes(?)

Enter a photo ID to view its details or 'b' to go back: ____

### Photo Details
Photo ID: 001

Path: /vacations/2025_spring/img001.jpg
Date: 03-26-2025 19:45
Location: Venice, Italy
Tags: gondola, canals, sunset
Notes: Peaceful gondola journey through Venice canals

1. Add/Edit Notes
2. Add/Edit Tags
3. Back to Photo List
4. Back to main menu

Enter an option (1-4): ____

***

## Expense Tracking (UC2)
1. Add New Expense
2. View Expenses
3. Expense Summary
4. Set Preferred Currency
5. Back to main menu

Enter an option (1-5): ____

### Add New Expense
* Amount: ____
* Currency (USD/EUR/GBP/JPY/etc.): ____
* Category (Accommodation/Activities/Food/Miscellaneous/Transportation): ____
* Description (optional): ____ (e.g.- Gondola ride through Venetian canals)

Saving expense...
<br> Expense saved!

1. Add another expense
2. Back to expense menu
3. Back to main menu

Enter an option (1-3): ____

### Expense Summary
Current expenses for "(active vacation)"
<br> Total in (preferred currency; e.g.-USD): $xxxx.xx

By Category:
- Accommodation: $xxx.xx
- Activities: $xxx.xx
- Food: $xxx.xx
- Miscellaneous: $xxx.xx
- Transportation: $xxx.xx

Press any key to return...

***

## Notes (UC3)
1. Create New Note
2. View Notes
3. Search Notes
4. Back to main menu

Enter an option (1-4): ____

### Create New Note
* Title:
* Content (end with empty line):
<br> Hired a gondolier.
<br> Took gondola through Venetian canals.
<br> Made stops visiting local shops.
<br> Had an amazing dinner at a local cafe.
<br> It was the best bolognese I've ever had!
<br> The server's name was Cecilia.
<br> I need to leave a glowing review for the incredible service!
<br> [empty line]

Note saved successfully!

1. Create another note
2. Back to Notes menu
3. Back to main menu

Enter an option (1-3): ____

***

## Daily Logs (UC4)

Select date (MM-DD-YYYY or 'today'): 03-26-2025

Daily summary: 03-26-2025
<br>Expenses: $432.83
<br>Notes: 3
<br>Photos: 12

Timeline:
09:45 - Photo: Delicious breakfast
10:15 - Expense: $25.00 - Food - breakfast at hotel
13:30 - Photo: Gondola ride
14:00 - Expense: $91.19
...

1. Edit Daily Log
2. Export Daily Log
3. View Log for Different Date
4. Back to main menu

Enter an option (1-4): ____

### Export Daily Log
Select date (MM-DD-YYYY or 'today'): 03-26-2025
<br>Export format:
1. Plain Text (.txt)
2. CSV (.csv)
3. Back

Enter option (1-3): ____

File path to save (default: vacation_log_03262025.txt): ____

Exporting...
<br>Daily log for "(date)" exported successfully! File saved to: (path)

Press any key to return...