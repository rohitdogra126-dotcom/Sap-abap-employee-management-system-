# SAP BAPI: employee data upload

From structure and table type to a remote-enabled function module and an upload report that writes employees into ZRHEMP_PRJ.

[Structure ZBAPI_EMP_PRJ](#s1)[Table type ZBAPI_EMP_PRJ1](#s2)[Function group ZBAPI_EMP_FG](#s3)[ZBAPI_EMP_UPLOAD: attributes](#s4)[Import and export parameters](#s5)[Source code](#s6)[Report ZBAPI_EMP: file selection](#s7)[GUI_UPLOAD and the BAPI call](#s8)[Employee table after upload](#s9)[Employee management system](#s10)[Full report code](#s11)

## Project summary

This practical was built in an SAP sandbox. It has two parts: (1) a BAPI-based upload that reads employees from a local file and saves them in a custom table, and (2) a report with a selection screen for create, update, delete and read, with output in an ALV grid.

| Object | Name | Purpose |
| --- | --- | --- |
| Structure | ZBAPI_EMP_PRJ | Employee ID, name, department, designation |
| Table type | ZBAPI_EMP_PRJ1 | Table of the structure, used as BAPI input |
| Function group | ZBAPI_EMP_FG | Holds the BAPI |
| Function module | ZBAPI_EMP_UPLOAD | Remote-enabled BAPI, returns BAPIRET2 |
| Table | ZRHEMP_PRJ | Stores employee records |
| Report | ZBAPI_EMP | Uploads a file with GUI_UPLOAD and calls the BAPI |
| Report | ZRH_MANAGEMENT_SYSTEM | Create, update, delete, read and ALV display |

Dictionary

## Structure ZBAPI_EMP_PRJ

Four CHAR components: EMP_ID (10), EMP_NAME (40), EMP_DEPT (20), EMP_DESI (30).

Structure ZBAPI_EMP_PRJ

Dictionary

## Table type ZBAPI_EMP_PRJ1

Table type whose line type is the structure ZBAPI_EMP_PRJ.

Table type ZBAPI_EMP_PRJ1

Function module

## Function group ZBAPI_EMP_FG

Function group created to hold the BAPI.

Function group ZBAPI_EMP_FG

Function module

## ZBAPI_EMP_UPLOAD: attributes

Processing type is Remote-Enabled Module, package $TMP.

ZBAPI_EMP_UPLOAD: attributes

Function module

## Import and export parameters

IT_DATA (TYPE ZBAPI_EMP_PRJ1) comes in, RETURN (TYPE BAPIRET2) goes out.

Import and export parametersImport and export parameters

Function module

## Source code

Checks for empty input, loops the data, runs MODIFY on ZRHEMP_PRJ, commits and fills RETURN.

Source codeSource code

Report

## Report ZBAPI_EMP: file selection

File picker with F4_FILENAME on the selection screen.

Report ZBAPI_EMP: file selection

Report

## GUI_UPLOAD and the BAPI call

Uploads the file into LT_EMP, then calls ZBAPI_EMP_UPLOAD and prints status and message.

GUI_UPLOAD and the BAPI callGUI_UPLOAD and the BAPI callGUI_UPLOAD and the BAPI call

Result

## Employee table after upload

ZRHEMP_PRJ shows 5 entries (1001 to 1005).

Employee table after upload

Result

## Employee management system

ALV output with salary column and the create, update, delete and read screen.

Employee management systemEmployee management system

Report

## Report ZRH_MANAGEMENT_SYSTEM: full code walkthrough

Frames taken in order from the screen recording of the ABAP editor. One report handles create, update, delete and read, and shows the data in an ALV grid.

Part 1

**Part 1.** Report header, data declarations and the start of the selection screen.

Part 2

**Part 2.** Selection screen block with the input fields (ID, name, department, salary, designation) and the radio buttons for create, update, delete and read.

Part 3

**Part 3.** START-OF-SELECTION begins; a check makes sure the employee ID is entered.

Part 4

**Part 4.** Create: inserts the record into ZRHEMP_PRJ and shows a saved or already-exists message.

Part 5

**Part 5.** Create logic continues and the Update branch starts.

Part 6

**Part 6.** Update: modifies the record for the entered ID and shows an updated or not-exist message.

Part 7

**Part 7.** Delete: removes the record for the entered ID and shows a delete message.

Part 8

**Part 8.** Read: selects all records into the internal table; a message shows if no record is found. ALV field catalog begins.

Part 9

**Part 9.** Field catalog entries for employee ID, name and department.

Part 10

**Part 10.** Field catalog for salary and designation, then the ALV grid function call starts.

Part 11

**Part 11.** REUSE_ALV_GRID_DISPLAY parameters (layout, field catalog, callbacks).

Part 12

**Part 12.** ALV call parameters continue.

Part 13

**Part 13.** ALV call ends with the table LT_EMP and exception handling.