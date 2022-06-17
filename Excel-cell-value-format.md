# I. Categories

Excel cell value format is rich and organized based on a category with details in some cases.

Here is the list of existing categories in Excel.
Only part of these categories are implemented in the library.

Name       | C# value type | Description | implemented?
:--        | :--           |  :--        | :--   
General    | string        | A basic string | yes     
Text       | string        | A text | no
Number     | int           | an integer value  | yes
Decimal    | double        | a double value | partially
DateTime   | DateTime      | Date, Time and dateTime cases | partially
Currency   | double        | currencies cases | partially
Accounting | double        | currency with some configurations | no
Percentage | double        | percentage number or decimal, like 10% | no
Fraction   | double        | Number fraction like 2/3 | no
Scientific | double        | scientific number like 12E03  | no 

# II. General Category

The General category represents a string value. It has one case, the General cell value format.
It's the default format.

Built-in code | Code | Example
:--           | :--  | :--  
0             | General0 | Hello

# III. Text Category

TODO: TBD

# IV. Number Category

The Number category represent an integer value. It has one case, the Number cell value format.

Built-in code | Code | Example
:--           | :--  | :--  
1             | General1 | 12

# V. Decimal Category

The Decimal category represent a double value. It has many different cases defined by a SubCode.

A decimal in Excel is defined by:

- SubCode, is a DecimalCode

- Decimal count after the dot

- Has thousand separator

- Negative option representation

TBD: update the table

Built-in code | SubCode         | dec count | format to set | Example       | output format
:--           | :--             | :--       | :--           | :--           | :--
2             | Decimal2        | 2         | -             | 25,88         |  
4             | Decimal4BlankThousandSep| 2 | -             | 120 000,50    |  


# VI. DateTime Category

The DateTime category is a more complex one. It has many different cases defined by a subCode.

Built-in code | SubCode         | format to set | Example       | output format
:--           | :--             | :--           | :--           | :--
14            | DateShort14     | -             | 25/03/2022    |  dd/MM/YYYYY
21            | Time21_hh_mm_ss | -             | 12:04:55      |  hh:mm:ss



# VII. Currency Category

TODO: TBD



