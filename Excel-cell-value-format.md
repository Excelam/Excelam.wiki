# I. Categories

Excel cell value format is rich and organized based on a category with details in some cases.

Here is the list of existing categories in Excel.
Only part of these categories are implemented in the library.

Name       | C# value type | Description | implemented?
:--        | :--           |  :--        | :--   
General    | string        | A basic string. | yes     
Text       | string        | A text. | no
DateTime   | DateTime      | Date, Time and dateTime cases | partially
Number     | int           | an integer value  | yes
Decimal    | double        | a double value | partially
Currency   | double        | currencies cases | partially
Accounting | double        | currency with some configurations | no
Percentage | double        | percentage number or decimal, like 10% | no
Fraction   | double        | Number fraction like 2/3 | no
Scientific | double        | scientific number like 12E03  | no 

# II. General Category

The General categorie has one case, the General cell value format.
It's a basic string. It's the default format.


Built-in code | Code | Example
:--           | :--  | :--  
0             | General0 | Hello

# III. Text Category

TODO: TBD

# IV. DateTime Category

The DateTime category is a more complex one. It has many details cases.

Built-in code | SubCode         | format to set | Example       | format structure
:--           | :--             | :--           | :--           | :--
14            | DateShort14     | -             | 25/03/2022    |  dd/MM/YYYYY
21            | Time21_hh_mm_ss | -             | 12:04:55      |  hh:mm:ss




TODO:
