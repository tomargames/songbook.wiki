### Application files
1. admin.json - establishes repositories and controls access to them
2. chordDB.json - for each key, all the chord names to point to the chord codes
3. codeDB.json - by code, points to the chord name for that code in each key
4. constants.json
5. musicConstants.json
### Repository files
1. config.json - establishes [decks](Decks), [tag categories](Tags), [review options](ReviewingCards), and [userFields](UserFields)
2. songBook.json - one record for each song
3. reviewSongs.json - review dates indexed by song
4. reviewDates.json - review dates indexed by date
5. reviewCharts.json - chart data for each song
6. chordUsage.json - from the chart data, indexed by codeDB codes

