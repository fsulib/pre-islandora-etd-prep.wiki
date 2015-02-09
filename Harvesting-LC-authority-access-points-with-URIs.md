## Harvesting LC authority access points with URIs

**In Excel**

With the existing list of authority URIs in Column B, use CONCATONATE to create commands in this format:

`./getlocvalue.sh http://id.loc.gov/authorities/names/[authority#]`

**In Command Line**

1. Navigate to the directory containing `./getlocvalue.sh`

*Example of the migration-scripts repo cloned to a desktop:* 

`cd /Users/Annie/migration-scripts/assets/`

2. Paste the `./getlocvalue.sh` commands

*Example:* 

    ./getlocvalue.sh http://id.loc.gov/authorities/names/no2007085308
    ./getlocvalue.sh http://id.loc.gov/authorities/names/no2007010343
    ./getlocvalue.sh http://id.loc.gov/authorities/names/no2008137573

**In Excel**

1. Copy the result from the shell and paste into a column for the authorized access point 
2. Sort that column A-Z
3. Cut the rows containing the URIs and paste into the column for the URIs 
