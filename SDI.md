# Synthetic Data Injector User's Guide

## Overview
The Synthetic Data Injector was created to allow [NIMBUS](https://github.com/ncar/nimbus) users to modify variables before NIMBUS processing. This ensures that derived variables are computed with the updated information. The Synthetic Data Injector allows the user to modify the measured values with a function; it allows the user to modify variables with a constant value, and also to inject information from a user-created ASCII file. To denote data modification the data quality flag in NIMBUS changes to "s" for synthetic data.

## Using the Synthetic Data Injector
<img src="https://github.com/user-attachments/assets/4677f91c-557c-40a4-9764-57175c834db2" width="400" alt="nimbus edit-variable window" align="right">

To use the Synthetic Data Injector, run NIMBUS by typing nimbus from the command prompt. If you wish to modify a variable with a constant value or with a function, simply double click on the variable name and NIMBUS' Edit Variable window will appear with synthetic data options.

* Enter either a constant value for the variable or select a function you would like applied to the existing values in the variable.
* Press the "Apply" button, and then the "dismiss" button for the window to go away.
* All variables except derived variables can be modified with synthetic data during each NIMBUS session.

### Derived Variables
Derived Variables have other variable names listed under the <span style="color:orange">calibration codes/dependencies</span> column. Simply double click on the variables and make modifications in the edit-variable window. Please note that even if the Edit Variable window is opened for derived variables, the synthetic data options are not available.

### Caution
Please also note that, while you are able to modify all non-derived variables, you are advised not to modify the variables hour, minute, second, day, month, and year. Although NIMBUS will run if these values are modified, if hour, minute and second are modified especially to a constant value you will only be able to see the modified value of time (hour:minute:second) in [NCPLOT](https://github.com/ncar/ncplot).

## Running the Synthetic Data Injector from a Configuration File
<img alt="nimbus edit-variable window" align="left" src="https://github.com/user-attachments/assets/1fbfdfb5-d0b5-4387-b913-7899a4fc62c8" width=400>

To inject synthetic data from a file the user should select the synthetic option from the file menu.

To create the synthetic data file the user can use any program that creates ASCII files; however each file created must follow the format specified below.

Below is an ASCII file that was created by nc2asc. On the first line, the extra spaces between the variable names and after the last variable name were deleted.

<img alt="SDI config file example" src="https://github.com/user-attachments/assets/199416ad-05cb-4544-8931-8770931f3c31" width=260>

Manual edits may be necessary to ensure that the user created ASCII file is organized appropriately. Modifications for some methods of ASCII file creation are discussed below. The synthetic data file must be in the specified format or the Synthetic Data Injector will not work properly and in turn NIMBUS will not work properly.

### Creating an ASCII file to work with the Synthetic Data Injector
Time must be the first data column in the file. It can be given a variety of names however it must be the first entry in the file, and it should be in the format hr:min:sec (or hr:min:sec:millisec for high-rate data). The first line of the file should contain time, followed by a single space, and names of the variables you wish to modify. Each variable name should be followed by a single space; however the last variable should be followed with a return to the next line.

Each line after the first should contain a time stamp and a value of each of the variables listed in the first line. As the user you are not to leave any variable value blank on any lines, or the SDI will not work correctly, and you must include twenty-five milliseconds when running high-rate data or NIMBUS will exit and tell you that you didn't provide the SDI with 25 milliseconds worth of data.

You should **not** create a file with missing values like the file pictured below.

<img width="260" alt="erroneous SDI config file with missing values" src="https://github.com/user-attachments/assets/f880f72c-3267-4fd3-b505-517ccea0e1db">


If you choose to create an ASCII file with [nc2asc](https://github.com/NCAR/aircraft_nc_utils), after creating the file, open the newly-created ASCII file in a text editor and remove all extraneous spaces in between the variable names, leaving only one space, and delete all the spaces after the last variable name on the first line. Save the modified file and you are ready to inject synthetic data.

If you choose to create an ASCII file with Microsoft excel,

1. enter the desired variable names, time-stamps, and values in the spreadsheet.
1. When you save the file, select save as type Text(MS_DOS) and save the file.
1. Assure Microsoft excel that you want to save in that format by clicking OK and then yes.
1. Close the Excel file, and tell excel you don't want to save the changes you've made to the file.
1. Next open the text file in a text editor. Replace the tab between each of the variable names with a single space.
1. Save the file

and you're ready to inject synthetic data.
