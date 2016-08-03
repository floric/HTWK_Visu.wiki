## How does it works?
- first of all we clean old tmp files and check if all options (like -f) get its input
- after this clean up, we create a db, a table score_value and a trigger - if it does not exists
- we need this trigger to monitor the columns - so we can savely insert the osm data (the filter of osmfilter is not exactly) 
- now our import.sh uses osmconvert64 to create a filtered.csv
- then the script creates a inserts.sql, by parsing and changing the csv to a huge `INSERT INTO` statement
- if a valid sql is created, we can now import all data into the schema: `life_quality`
- do you want to see the `INSERT` statements and the converted csv, just comment from `line 142` to the `EOF` (so the files will never removed and the statements will never call) 
- you will see then a `tmp` dir, with the `insert.sql` and the `filtered.csv` 

## How to use it?
- install mysql 5.6 server with: `sudo apt-get install mysql-server-5.6`
- use the credentials: `username - 'root',password - ''`
- use the import-file like this if you want to clean the db and create a new one with the osm:
`bin/import.sh -c -f data/sachsen-filtered.osm`
- and if you want to import additionaly, only: `bin/import.sh -f data/sachsen-filtered.osm`

## Warning on insert???
If you got this warning:
`WARNING: Imported 13771 records, but MySQL inserted 13768 records!`
- nothing is wrong with your import.sh
- this means that the osm-filter is not exactly and creates an osm-file that have absent values (empty name...)
- the created trigger reroll the insert, if such an absent value will be inserted

