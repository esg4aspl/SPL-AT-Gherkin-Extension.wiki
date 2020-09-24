Welcome to the cherry wiki! 

This library and extension was inspired by [Cucumber](https://cucumber.io/) and [Gherkin](https://cucumber.io/docs/gherkin/). 
To understand motivation of this language and extension, you can also check [paper](https://ieeexplore.ieee.org/document/8754465 "SPL-AT Gherkin: A Gherkin Extension for Feature Oriented Testing of Software Product Lines") which is published on 09 July 2019 to 2019 IEEE 43rd Annual Computer Software and Applications Conference (COMPSAC) with Tuğkan Tuğlular.

## Tags
Tag structure is prepared to make transaction from cherry language to auto generated java code which are executable automated acceptance tests.In this structure, there are two different tags, which are address sign (@) and dollar sign ($). These tags must be used together in scenario sentences to generate code. 

### address sign (@)
@ tag is used to define UI components such as Edit Text, Button, Text View etc. PAGE, BUTTON, EDITABLE TEXT (EDIT_TEXT in short), and TEXT_VIEW keywords are used with @ tag. Element id should be set after usage of this tag. Please check examples. 

### dollar sign ($)
$ tag is used to define UI components behavior. OPENED, ENTERED, CLICKED, ENABLED, DISABLED, and SHOWN adjective keywords are selected to represent events.

### @-$ pairs
You should use $ tag with related @ tag. Table shows that where to use these related pairs. These pairs are allowed in Scenario Outline of cherry to generate test methods with the correct source codes, for now.

| Where to use  | @ Tags | $ Tags |
| ------------- | ------------- | ------------- |
| Given, When  | @PAGE  | $OPENED  |
| Given, When  | @BUTTON  | $CLICKED  |
| Given, When  | @EDIT_TEXT | $ENTERED  |
| Given, When  | @TEXT_VIEW  | $SHOWN  |
| Then  | @PAGE | $OPENED |
| Then  | @BUTTON  | $ENABLED OR $DISABLED  |
| Then  | @EDIT_TEXT  | $ENABLED OR $DISABLED  |
| Then  | @TEXT_VIEW | $SHOWN |

### Scenario Outline Schema
**Feature:** This is the title of feature <br>
**Scenario Outline:** This is the title of scenario outline <br>
**Given** ``diff - @PAGE ``` this_is_identifier is $OPENED <br>
**When** <parameter_for_edit_text> is $ENTERED on @EDIT_TEXT <br>
**And** @BUTTON this_is_identifier_of_button is $CLICKED <br>
**Then** @PAGE <parameter_for_page> is $OPENED <br> <br>
**Examples:** <br>
| parameter_for_edit_text | parameter_for_page | <br>
| this_is_value_1_for_edit_Text | "this_is_value_1_for_page" | <br>
| this_is_value_2_for_edit_Text | "this_is_value_2_for_page" | <br>

```diff
- text in red
+ text in green
! text in orange
# text in gray
@@ text in purple (and bold)@@
```