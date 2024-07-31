# Motivation

This tutorial is based on the real application of MetaConfigurator in the field of chemistry.

Traditionally, in many research fields and also in industry, Microsoft Excel files are used to organise data.
While Excel is user friendly and many professionals have good Excel skills, data in Excel sheets is intended mainly for human use and lack good machine readability.

To get the full benefits of modern tools and automated data processing (e.g., running Python code on data, machine learning, etc.), the data must be brought into a machine readable format. 
This can be done by hand, which is tedious.

However, MetaConfigurator offers an easy solution: by the press of a few buttons, Excel tables can be imported by MetaConfigurator, into a standardised machine readable format called JSON. 
Also, MetaConfigurator generates something called a "schema", which will come in useful when you want to share your data with others. 
It is used for communicating the format and structure of your data and allows validation and more.



# 1. Save Microsoft Excel file as CSV

Skip this step if you already have your data in the CSV format.


## 1.1 In Excel: click _Save file As_

<img width="600" alt="image" src="https://github.com/user-attachments/assets/19b1be93-4676-4ccb-b599-9d1b16283ca4">

## 1.2 Save as CSV file

<img width="500" alt="Screenshot 2024-07-29 at 10 06 40" src="https://github.com/user-attachments/assets/12899e95-7d44-40bd-aae2-0d4cddbd0f3e">

## 1.3. Open the CSV in a text editor to verify that it looks good. Remove empty rows if necessary.

<img width="600" alt="image" src="https://github.com/user-attachments/assets/4412e97e-37df-4efc-80dc-341f591de850">


# 2. Import CSV into MetaConfigurator

## 2.1 Press _Import Data_

<img width="200" alt="image" src="https://github.com/user-attachments/assets/95a00463-f0c5-48c9-9436-ffeef8c9ade0">

## 2.2 Press _Import CSV Data_

<img width="200" alt="image" src="https://github.com/user-attachments/assets/1b7ec439-cf93-4112-a130-eeccde56455e">

## 2.3 Select your CSV Document in the Dialog that opened up

<img width="600" alt="image" src="https://github.com/user-attachments/assets/e21459c1-33d9-4894-8c24-2a9328129436">

The tool automatically detects what delimiter and decimal separator the CSV file is using. 

## 2.4 Keep the _Independent Table_ and _Infer and generate schema for the data_ options selected. 

<img width="556" alt="Screenshot 2024-07-29 at 13 01 28" src="https://github.com/user-attachments/assets/57b23f6c-9c2f-4dea-9b02-aa64dca69c1d">

## 2.5 Press the _Import_ button to import the data and generate the schema for it.

<img width="573" alt="Screenshot 2024-07-29 at 12 59 57" src="https://github.com/user-attachments/assets/0b7346f6-f998-4146-b48e-2877888dc1f0">

## 2.6 Successful CSV import

<img width="435" alt="image" src="https://github.com/user-attachments/assets/f7e6f63f-8b8c-4fae-8632-88b009f5a06b">


# 3. Merging the existing data with a second CSV file (analogous to SQL JOIN operation)

## 3.1 Press _Import Data_

## 3.2 Press _Import CSV Data_

## 3.3 Select your second CSV Document in the Dialog that opened up

<img width="600" alt="image" src="https://github.com/user-attachments/assets/e21459c1-33d9-4894-8c24-2a9328129436">

## 3.4 Select the _Expand with Lookup Table_ option

<img width="842" alt="Screenshot 2024-07-29 at 13 08 37" src="https://github.com/user-attachments/assets/f973b4d5-85e8-402d-9aef-603f10918daf">

In _A_ select the column from your new CSV, which is the primary key. The values in this column must be identical to the values of a given property _C_ of table _B_ of the already imported CSV.

Example:
In chapter 2 we import a table with persons, containing their names, birthdate and address city zip code.
Using chapter 3, we could then expand the zip code property by using a second table which stores information about each zip code (e.g., written name of the city, population, name of state). 
All of the information of the corresponding zip codes would then be imported directly into the properties of each person.

## 3.5 Press the _Import_ button

## 3.6. Successful CSV expansion

<img width="460" alt="image" src="https://github.com/user-attachments/assets/9a9f6b1d-2101-4f13-9635-81a72abbf002">


# 4. Using MetaConfigurator to edit data

Edit the data either using the left panel (raw text editor), or by using the graphical user interface on the right side.
Changes are synchronised across both panels.

<img width="1128" alt="image" src="https://github.com/user-attachments/assets/3823268e-1314-4e6a-96ee-7192600f117e">

Click the arrows to expand or collapse objects.

<img width="752" alt="Screenshot 2024-07-29 at 14 43 57" src="https://github.com/user-attachments/assets/0054ad8e-aa9b-4514-a599-b04e171e0847">


# 5. Using MetaConfigurator to edit the schema

The schema is a file, which defines how the data has to look like and which constraints it has to comply with.
It can be edited, to change the name or datatype of properties, add or remove properties, add constraints (e.g., minimum length of a string) and more.
When importing the CSV files in chapter 3 and 4, we let MetaConfigurator automatically generate the corresponding schema. 
This generated schema can then be tweaked by hand. 

Navigate to the _Schema Editor_ view by clicking in _Data Editor_ on top left and then clicking on _Schema Editor_.

<img width="300" alt="Screenshot 2024-07-29 at 15 22 23" src="https://github.com/user-attachments/assets/efabada1-20d0-424c-8d98-922cc1c4e89d">

<img width="968" alt="image" src="https://github.com/user-attachments/assets/889beec6-3a88-42b7-ba45-3c9c49464ebb">

On the top toolbar, the panels to display can be changed. For example, a schema diagram view can be opened and the text editor view closed.

<img width="349" alt="Screenshot 2024-07-29 at 15 30 45" src="https://github.com/user-attachments/assets/c27c160e-0961-4627-922d-4c5c114e7185">

<img width="986" alt="image" src="https://github.com/user-attachments/assets/c295f2d0-5408-4ff0-a277-fdd988e2378c">


# 6. Reaping the benefits: Application

Once your data is in the machine readable JSON format, programming languages, tools, machine learning and more can be applied on your data.
This chapter provides an application example based on the Chemistry data we imported in the previous chapters.




