## How to configure maven project to tomato?
1. Select tomato from Extensions section.
2. Enter Feature directory path that includes feature files which are written in cherry. (/Users/username/projectFolder/featureFolder/)
3. Enter Page directory path that includes auto-generated page classes. (/Users/username/projectFolder/pageFolder/)
4. Enter Test directory path that includes auto-generated test classes. (/Users/username/projectFolder/testFolder/)
5. Enter directory of testng.xml path. (/Users/username/projectFolder/testngXMLFolder/) <br>
![](https://github.com/esg4aspl/SPL-AT-Gherkin-Extension/blob/master/SPL-AT-Gherkin-VSCode/resources/gif/how_to_configure_tomato_2.gif)

## How to create feature file for cherry language?
1. Open Command Plate (cmd+shift+p)
2. Enter **New Feature** command
3. Enter name of feature (Example: thisIsAFeature)
4. Press Enter.
![](https://github.com/esg4aspl/SPL-AT-Gherkin-Extension/blob/master/SPL-AT-Gherkin-VSCode/resources/gif/how_to_create_a_new_feature.gif)

## How to delete exist feature file?
1. Open Command Plate (cmd+shift+p)
2. Enter **Delete Feature** command
3. Enter name of feature (Example: thisIsAFeature)
4. Press Enter.
![](https://github.com/esg4aspl/SPL-AT-Gherkin-Extension/blob/master/SPL-AT-Gherkin-VSCode/resources/gif/how_to_delete_a_feature.gif)

## How to generate automation code?
When scenarios are written in cherry language, 
1. Open Command Plate (cmd+shift+p)
2. Enter **Generate Code** command
3. Refresh Code side.
![](https://github.com/esg4aspl/SPL-AT-Gherkin-Extension/blob/master/SPL-AT-Gherkin-VSCode/resources/gif/how_to_generate_code.gif)

## How to configure test environment to the project?
After code generation operation, BaseTestNG class is created under Test folder. And, you can edit/add your test environment variables driver and wait in **setup()** method.

 `@BeforeClass` <br />
 `public void setup() throws InterruptedException` <br />
 `{` <br />
   `//Appium driver configurations here.` <br />
 `}` <br />
