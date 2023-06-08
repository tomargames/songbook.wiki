## in /programs
1. **Songs.py** - main module
2. **getCH.py** - gets a chart record for a song
3. **index.py** - brings up the application
4. **srchResults.py** - performs searched and returns results to application
5. **chordWork.py** - local use only
6. **reports.py** - stub for reports menu
7. **chordPalette.py** - local use only
8. **getHistory.py** - gets review history for a song
9. **saveAdminFile.py** - saves admin file
10. **dataList.py** - creates a list of selections for the search bar
11. **tagList.py** - creates a list of selections of tags within a tag category
## in /js
1. **songbook.js** - javascript functions
2. **songs.css** - css for the application
3. **Repository folders** - stores owner media content for each repository
## in /data
### Application files - accessed by all repositories
1. **xxxxxxxxxx.json** - establishes repositories and controls access to them
2. **chordDB.json** - for each key, all the chord names to point to the chord codes
3. **codeDB.json** - by code, points to the chord name for that code in each key
4. **constants.json**
5. **musicConstants.json**
### Repository files - in the data folder for each repository
1. **config.json** - establishes [decks](Decks), [tag categories](Tags), [review options](ReviewingCards), and [userFields](UserFields)
2. **songBook.json** - one record for each song
3. **reviewSongs.json** - review dates indexed by song
4. **reviewDates.json** - review dates indexed by date
5. **reviewCharts.json** - chart data for each song
6. **chordUsage.json** - from the chart data, indexed by codeDB codes
## in /metronome
All files for the metronome: js, css, and data
## in Local Storage - stored on each device being used
1. **songBookRR** - first character is O(wner) or U(ser), the rest is the repository (folder) 
2. **songBookDD** - 0 or 1 for each deck within the repository
3. **songBookRows** - manually set using Preferences, number of lines per page on chart display
4. **songBookCols** - manually set using Preferences, number of columns per page on chart display
## in Session Storage - stored only for each session
1. **lastSortedCol** - reflects the last Tag column sorted by on the list page, if you sort same column again, reverses direction

