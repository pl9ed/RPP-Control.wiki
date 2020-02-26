Welcome to the RPP-Control wiki!

See the sidebar for details about VIs within specific components

#### Input Components
importExcel - read data from Excel file

importExcel_DDE - read data from Excel file

importValue - read data from delimited data (txt,csv,tsv,etc)

#### Logic/Decision Components
group_data - bundles data corresponding to each sample (i.e. COM port, RPP value, pump output, etc associated with each specific rat is grouped together) 

system_logic - decides infuse/withdraw/no action

#### Output Components
placeholder

#### Other Components
front_panel - overall main program responsible for connecting components together and interfacing with the user

spoof_data - periodically generates random numeric values, for testing

spoofExcel - periodically writes random numeric values to an Excel file, for testing

## Relevant CS Concepts
**integer**: int, straightforward numerical integer values 

e.x. 1, 0, 32

**float and double**: flt/dbl, floating point precision numerical values ([see Wikipedia for details](https://en.wikipedia.org/wiki/Single-precision_floating-point_format)), for our purposes we can think of these as numbers with decimals 

e.x. 23.50, 3.14159, 1.00

**string**: str, essentially text, you can also have numbers and special characters, but note that a string number is NOT the same as numerical data type (i.e. the string "123" is not the same as the int or dbl 123)

e.x. abc, John Smith, 123!@#