## in /programs
1. **Songs.py**
2. **getCH.py**
3. **index.py**
4. **srchResults.py**
5. **chordWork.py**
6. **reports.py**
7. **chordPalette.py**
8. **getHistory.py**
9. **saveAdminFile.py**
10. **dataList.py**
11. **tagList.py**
## in /js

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

## in Local Storage - stored on each device being used
1. **songBookRR** - first character is O(wner) or U(ser), the rest is the repository (folder) 
2. **songBookDD** - 0 or 1 for each deck within the repository
3. **songBookRows** - manually set using Preferences, number of lines per page on chart display
4. **songBookCols** - manually set using Preferences, number of columns per page on chart display
## in Session Storage - stored only for each session
1. **lastSortedCol** - reflects the last Tag column sorted by on the list page, if you sort same column again, reverses direction

