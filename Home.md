# Scenario: A Day in the Life of Marco
### Morning
Marco sits on the balcony of his beachside hotel, sipping coffee and admiring the sunrise. He takes a photo on his phone, thinking, “This view is unforgettable.” But when he scrolls through his gallery, it’s filled with random shots from other trips, and he struggles to remember where and when they were taken.

### Late Morning
While exploring a local market, Marco buys a handcrafted bowl and scribbles the price and shop name on a scrap of paper. “I’ll want to remember this later,” he says, stuffing the note into his pocket, where it joins other crumpled notes from the past week.

### Lunch
At lunch, Marco overhears another traveler talking about their blog. “I document every trip with notes, photos, and costs,” they say. Marco nods, wishing he had a simple way to keep track of his experiences without needing a full blog setup.

### Afternoon
After lunch, Marco hikes up a hill to visit a famous temple. He loves the view but forgets the name of the guide who shared interesting stories about the site. “I should’ve written it down somewhere,” he thinks as he heads back down.

### Evening
Back at the hotel, Marco flips through his notebook to organize his thoughts about the day. Between half-written entries and missing details, it’s hard to make sense of it all. “I need something to help me track my trips better,” he sighs, resolving to find a more structured way to journal.

<br>

# Business Requirement
Create a software application that helps people (vacationers) document their vacation data & photos in a convenient format.

<br>

# Use Cases
### UC1: Collect and store photos and corresponding data
  * FR1: [Vacationer takes/uploads existing photos](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/1)
    * NF1: [Photo uploads should take less than 5 seconds](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/6)
  * FR2: [App stores picture metadata](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/2)
    * NF2: [Metadata extraction capability should be available offline with automated syncing the next time online](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/7)
  * FR3: [Vacationer adds notes/tags to photos](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/3) (if desired)
  * FR4: [App will include a photo gallery](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/4)
    * NF3: [Photo storage shouldn't take up too much space and should be available offline](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/8)
  * FR5: [Photo gallery will be searchable/filterable](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/5)
    * NF4: [UI should be intuitive](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/9)

### UC2: Collect expense data
  * FR6: [User enters expenses](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/10)
    * NF5: [Expenses shouldn't take longer than 5 seconds to log](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/14)
    * NF6: [App should be secure to hold financial data](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/15)
  * FR7: [App summarizes expenses](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/11)
  * FR8: [App converts currencies to user-chosen native currency](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/12)
    * NF7: [Currency conversion should work offline](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/16)
  * FR9: [Expense tracking service](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/13)
    * NF8: [Visualize expenses](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/17)

### UC3: Collect vacationer notes
  * FR10: [User inputs notes (text, voice, voice-to-text)](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/18)
    * NF10: [Voice-to-text conversion should be at least 90% accurate](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/22)
    * NF12: [Multiple languages should be allowed for voice-to-text capability](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/24)
  * FR11: [App stores notes](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/19)
    * NF9: [Notes should be saved within 5 seconds of entry](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/21)
    * NF11: [Notes should be available offline with automated syncing the next time online](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/23)
  * FR12: [Notes should be searchable/filterable](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/20)

### UC4: App will compile/summarize/visualize daily activity
  * FR13: [Daily activity will be automatically compiled](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/25)
    * NF13: [Compiling into a daily log should take no longer than 5 seconds](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/29)
    * NF14: [Daily log compilation should be able to occur offline](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/30)
  * FR14: [Vacationer can edit the daily log](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/26)
  * FR15: [Daily log should be exportable](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/27)
    * NF15: [Log file formats should look professional](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/31)
  * FR16: [App will automatically visualize daily events](https://github.com/dngrwllrbnsn/CS690-VacationApp/issues/28)

<br>

# Constraints
* Must use .NET framework and C# language+
* UI will be a .NET console project
* Must recognize & generate common file formats (PDF, xlsx, jpeg, etc.)
