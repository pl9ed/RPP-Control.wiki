## importExcel
**INPUTS**: filepath (path), data range (string)

**OUTPUTS**: numerical data from the specified data range (double array)

Reads in Excel data using ActiveX methods. The data from Excel is imported as a string and then converted into double using "Fract/Exp String to Number". As a result, any non-numeric data within this range will also be converted into its double value.

## importExcel_DDE
**INPUTS**: filename (string), row (int), column (int)

**OUTPUTS**: data at specific cell (double)

Reads in data from Excel spreadsheet named *filename* at cell (*row*,*column*) using OpenDDE. The file must be open in Excel prior to running the program. The data from Excel is imported as a string and then converted into double using "Fract/Exp String to Number". As a result, any non-numeric data within this range will also be converted into its double value.

## importValue
**INPUTS**: filepath (path)

**OUTPUTS**: data (double array)

Simple VI that reads in delimited data from *filepath* and outputs data in a double array. Uses LabVIEW "Read Delimited Spreadsheet." Delimiter can be changed. Type of file does not matter, but will typically be txt, csv, or tsv.