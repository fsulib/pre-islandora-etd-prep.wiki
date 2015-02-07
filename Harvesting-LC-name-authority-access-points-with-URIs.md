## Harvesting LC name authority access points with URIs

**In Excel**

With the existing list of name authority URIs in Column B, use `CONCATONATE` to create commands in this format:

    curl -I http://id.loc.gov/authorities/names/[authority#]

*Example:* 

    curl -I http://id.loc.gov/authorities/names/no2007085308
    curl -I http://id.loc.gov/authorities/names/no2007010343
    curl -I http://id.loc.gov/authorities/names/no2008137573


**In Command Line**

Paste the commands then press `return.`

**In Excel**

1.	Copy the resulting authorities' RDF header data from the shell and paste into Column A 
2.	Select Column A
3.	Use Conditional Formatting to highlight cells beginning with `X-URI: http://id.loc.gov/authorities/names/`
4.	Use Conditional Formatting to highlight cells with a different color that start with `X-PrefLabel: `
5.	In Sort, add two levels to Sort by Column A on cell color = no cell color and Sort by Column A on cell color = cell color for the `X-URI:` rows
6.	Delete the rows with no cell color
7.	Cut the rows colored for `X-PrefLabel:` and paste into column B
8.	Add a row for the headers **URI** and **Authorized Name**
9.	Use find and replace to delete "X-URI: " and "X-PrefLabel: "
