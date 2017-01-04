# The Reason
While working with databases in the context of Camunda BPM, we encounter some funny facts about databases and how they differ from each other.

## Identifiers
The max length of an identifier differs between dbs:
* Oracle: max of 30 characters for a table/index name
* Oracle: the maximum number of characters to store is restricted to 2000 (so ```Nvarchar2(2000)```) 