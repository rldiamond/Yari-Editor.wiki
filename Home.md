# Yari Editor User's Guide

## Section 1: User Interface
Yari Editor's user interface is designed to be simple to understand and familiar to use. However, as with any application, there may be some confusion about certain elements. In this section, we will cover how to properly use the main interface elements and get off to a quick start making your own decision table files.

### 1.1 - Welcome Screen
![](images/welcome_view.png)

Upon launching the application, you will be greeted by the welcome screen. Here, you are provided with quick links to get started immediately.

The left of the welcome screen displays recommended files. These are files you recently worked on, or files found in your project directory, which can be set within the application's settings. Double-clicking on any of these will open the file immediately.

**Note:** As Yari Editor uses XML files instead of a proprietary format, any XML file found in your projects directory will be displayed. However, only XML files formatted specifically for Yari can be opened in Yari Editor.

On the right, we have the option to create a new document, or open one from a file.

In the lower right, clicking the cog icon will open the application settings.

### 1.2 - Editor Layout
![](images/editor_layout.png)

After opening or creating a file, the editor is shown. The editor is split into three section: the tools (on the left), the menu (on the top), and the editor (in the center).


#### 1.2.1 - Tools
Clicking on any of the tools will display them in the center. Each of these tools will be covered in their own section below.

Available Tools:

* Actions Editor
* Conditions Editor
* Row Data Editor
* General Data Editor
* Java Code Generator

#### 1.2.2 - Menu
The menu provides various common utilities. Selecting the hamburger (three stacked horizontal lines) will cause the menu to appear.

Available Menu Items:

* New: create a new document
* Open: open a document from a file
* Save: save the current document
* Save As: save the current document as a new document
* Settings: display the application settings
* Print: print the current document
* Exit: exit the aplication

### 1.3 - Validation
An important part of successfully creating a decision table is ensuring the data in it is valid. Yari Editor provides extensive validation services for this reason.

Yari Editor continuously validates the entire document in the background as you make adjustments.

#### 1.3.1 - Valid Indicator
In the lower right corner of the tools menu (on the left side of the screen), you will find the valid indicator. This shows at-a-glance the validation status of the document.

If all validations pass, a green check within a circle will be displayed: ![](images/validindicator_valid.png)

If any validaiton fails, a red circle with an exclamation inside will be displayed: ![](images/validindicator_invalid.png)

#### 1.3.2 - Validation Log
![](images/validationlog.png)

Knowing your data is invalid is only helpful if you can find why and where the invalid data is. This is why Yari Editor now includes a validation log. To view the validation log, you simply need to click the validation indicator when the table is invalid.

The log displays every item that failed validation with plenty of detail. Yari Editor can help even further- double clicking on an entry in the log will bring you right to the editor to fix the error.

### 1.4 - Toast Messages
![](images/toast.png)

Some times it's best to know things immediately. That's why Yari Editor now informs you of important information via unobtrusive toast messages.

## Section 2: Tools

### 2.1 - Actions
![](images/actions_editor.png)

Actions are entities that are supplied to an action method in a rule, if all conditions are met. The Actions tool allows for actions to be created, edited, and removed.

The Actions tool contains a table which consists of three columns:

1. **NAME**: this column provides an user-friendly name for the action. In essence, it has no _real_ effect on decision logic, however it can help users more easily understand a confusing table.
2. **METHOD NAME**: this column provides the method name Yari core will look for. The method name much match exactly the method name found in the Java rule object.
3. **DATA TYPE**: this column allows for the selection of compatible Java data types. These are automatically listed for you in a drop-down menu. This is the type that will be supplied by Yari core to the method.

Actions can be reordered via drag-and-drop or by utilizing the keyboard shortcut.

### 2.2 - Conditions
![](images/conditions_editor.png)

Conditions are entities that must be met for the associated action data to be sent to the Java rule class. The Conditions tool allows for conditions to be created, edited, and removed.

The Conditions tool contains a table which consists of four columns:

1. **NAME**: this column provides an user-friendly name for the action. In essence, it has no _real_ effect on decision logic, however it can help users more easily understand a confusing table.
2. **METHOD NAME**: this column provides the method name Yari core will look for. The method name much match exactly the method name found in the Java rule object.
3. **DATA TYPE**: this column allows for the selection of compatible Java data types. These are automatically listed for you in a drop-down menu. This is the type that Yari core will be expecting to be returned from the method.
4. **COMPARATOR**: this column allows for the selection of available comparators. This decides how the condition logic should function. For example, choosing ```GT```, meaning 'greater than' will let Yari know you are expecting the value received by Yar from the condition method to be greater than the data entered for the condition in order for it to be evaludated as true.

Conditions can be reordered via drag-and-drop or by utilizing the keyboard shortcut.

### 2.3 - Rows
![](images/rows_editor.png)

Rows determine the logic of your table. Yari will search each row for one which all conditions are met, and call the coordinating action methods.

This table changes depending on your personal layout of conditions and actions, however the base organization remains the same.

On the far left, you will always be presented with the row number. In the event that more than one row matches, Yari will select _the lowest row number_. Therefore, strategically placing your rows can affect the result of the rule. Rows can be reordered via drag-and-drop or by utilizing the keyboard shortcut.

#### 2.3.1 - Validation
This is where you're likely to run into validation problems. For example, after adding a new row, your table is suddenly invalid! This is true- as you haven't entered data into each row cell, and Yari core will not know how to handle it.

You may also run into data type conversion issues. If you chose ```integer``` as your condition data type, but accidently entered ```one```, Yari will not be able to convert this, and thus your document will fail validation.

Be sure to review the validation logs if you are having trouble getting your table to validate.

### 2.4 - General
![](images/general_editor.png)

The General tool allows editing of miscellaneous table data, such as:

* **Table Name**: The table name does not affect decision logic, and is merely used for ease of use.
* **Table Description**: The table description does not affect decision logic, and is merely used for ease of use.
* **Rule Name**: The rule name is utilized in the generation of the skeleton Java code.

### 2.5 - Java Code
![](images/code_generator.png)

The Java Code tool generates a template that can easily be copied into Java code to quickly get started creating the Rule object required by the Yari core.

A copy button is provided to quickly copy the generated code to the clipboard for immediate use.

## Section 3: Keyboard Shortcuts
Yari Editor comes equipped with numerous keyboard shortcuts to make the process of creating and editing your tables quicker and easier. Many keyboard shortcuts are similar to what you'd find in many applications. You will find a table of supported keyboard shortcuts below:

| Key Combination | Action        |
|-----------------|---------------|
| CTRL + S        | Save          |
| CTRL + P        | Print         |
| CTRL + O        | Open          |
| CTRL + N        | New           |
| CTRL + V        | Re-Validate   |
| CTRL + R        | Add Row       |
| CTRL + DEL      | Delete Row    |
| CTRL + UP       | Move Row Up   |
| CTRL + DOWN     | Move Row Down |

## Section 4: Excel Importing
Yari Editor is capable of importing Excel files if that is the user's preferred method. A compatible template for importing is available [here](../blob/master/src/test/resources/test_excel_table.xlsx).

![](images/excel.png)

The first five rows are dedicated to defining conditions and actions. The provided Excel template includes data validation for these cells for easier data entry.

1. Type: Enter either ```condition``` or ```action```.
2. Data Type: Enter any valid data type.
3. Comparator Type: Enter any valid comparator.
4. Method Name: Enter a method name.
5. Name: Enter a user-friendly name.

The following rows are for entering your row data. There can be any number of rows, but each column containing a condition or action should have a value (do not leave any blank cells in a row you intend to use).