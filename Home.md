# Slowly changing dimension
* Reference: https://en.wikipedia.org/wiki/Slowly_changing_dimension
* A slowly changing dimension (SCD) in data management and data warehousing is a dimension which contains relatively static data  which can change slowly but unpredictably, rather than according to a regular schedule.
* Some scenarios can cause referential integrity problems. Dealing with these issues involves SCD management methodologies referred to as Type 0 through 6.

## Type 0: retain original (contant, no change)
* The Type 0 dimension attributes never change and are assigned to attributes that have durable values or are described as 'Original'. Examples: Date of Birth. Type 0 applies to most date dimension attributes.

## Type 1: overwrite
* This method overwrites old with new data, and therefore does not track historical data.

## Type 2: add new row
This method tracks historical data by creating multiple records for a given natural key in the dimensional tables with separate surrogate keys and/or different version numbers. Unlimited history is preserved for each insert.
<html>
<body>
<!--StartFragment-->

Supplier_Key | Supplier_Code | Supplier_Name | Supplier_State | Version
-- | -- | -- | -- | --
123 | ABC | Acme Supply Co | CA | 0
124 | ABC | Acme Supply Co | IL | 1

<br class="Apple-interchange-newline"><!--EndFragment-->
</body>
</html>
