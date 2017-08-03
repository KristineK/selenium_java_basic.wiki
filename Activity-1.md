### Activity 1
Open in browser https://github.com/KristineK/new_project
(the link should have also send send to you via email)

Try:
1) Running [Sample1](../master/src/selenium/sample/Sample1.java) as jUnit and see output
2) Debug Sample1 with breakpoints
3) Change the URL, run and see how output changes
4) Commit our changes to git in our branch (<name_surname>) (see summary step 5 above)

### Activity 2
Create new “Sample2.java”

Note: page to use “Page Examples” -> “Locators” (https://kristinek.github.io/test-sample/examples/loc)

Create a  new test method:
1) findElementByID (where you find element by id “heading” and then printout the text of this element)  // "Base page"
2) findElementByName (where you find element by name “randomButton” and then printout “value” attribute of this element)  // "This is a button"
3) findElementByTagName (where you find element by tagName “h1” and then printout “id” attribute of this element)  // "heading"
4) findElementByClassFirst (where you find element by className “text” and then printout the text of this element) // "sample text 1"
5) findElementByClassAll (where you find elements by className “text” and then printout number of elements // 5the text of this elements  // “sample text 1”; “sample text 2”; “unbelievable sample text”; “amazing sample text”; “dummy text”3rd element) // "unbelievable sample text"
6) findElementByXPath (where you find element by xpath “//div[@id='nonStandartText']/*[contains(@class, 'amazing')]” and then printout the text of this element // amazing sample textwhere you find element by xpath “//p[@class='text' and @id='dummy']” and then printout the text of this element) // dummy text
7) findElementByCssName  (where you find element by css “div#nonStandartText > .amazing” and then printout the text of this element // amazing sample textwhere you find element by css “.text#dummy” and then printout the text of this element) // dummy text

Push all your changes to git

All implementation: [Sample2.java](../master/src/selenium/sample/Sample2.java)

#### Small test on locators
https://goo.gl/forms/6AZsHBnvBPkfjuOp2


### Activity 3
Create new “Sample3.java”

Note page to use “Page Examples” -> “Locators” (https://kristinek.github.io/test-sample/examples/loc)

Create a  new test method:
1) assertEqualsExample (where you compare text "Base page“ with text from element with id “heading” via “assertEquals”where you check that the number of items with class name “text” is 5 via “assertEquals”)
2) assertTrueExample (assertTrue with “String.equals()”, “String.contains()”, “String. equalsIgnoreCase()”)
3) assertFalseExample (assertFalse with “!String.equals()”, “String.equals(“not”)”, “String. contains(“not”)”)
4) failExampleWithDefaultError (see how fail() works)
5) failExampleWithCustomError (see how fail(“w/m”) works)
6) assertEqualsExampleWithDefaultError (try { assertEquals(exp, act) } catch (ComparisonFailure e) { System.err.println(); e.printStackTrace(); } )
7) assertEqualsExampleWithCustomError (try { assertEquals(“custom message”, ext, act) } catch (ComparisonFailure e) { System.err.println(); e.printStackTrace(); })
Push all your changes to git

All implementation: [Sample3.java](../master/src/selenium/sample/Sample3.java)

### Activity 4
Create new “Sample4.java”

Note page to use “Page Examples” -> “Actions” (https://kristinek.github.io/test-sample/examples/act)

Create a  new test method:
1) clickLink (check current url, click on link with cssSelector “a[title='Link 1']”, check element with tagName “h1” text and current url)
2) clickButtonAndSeeOrHideText (check that element with id “show_me” is not displayed, “show_text” is enabled, “hide_text” is not enabled, then click on “show_text” and check that “show_me” is displayed, “show_text” is not enabled, “hide_text” is enabled, then click on “hide_text” and check “show_me” is not displayed, “show_text” is enabled, “hide_text” is not enabled) 
3) entertextInTextArea (check text and value of element with id “vfb-10”, then send keys to that element and check text and value again. Now clear content of element and send some other keys, check text and value)
4) enterTextInTextBox (check text and value of  element with id “vfb-9”, send keys to this element, check text/value, clear and send some other keys, check text/value)
5) selectCheckBox (create a “for” loop for element with selector “.w3-check[type='checkbox']”, within loop check that checkbox is not selected, then click on it and check that it is selected, then click againThen via getElements check that “option 3” is not selected, then click on it and check then element with css “".w3-check[value='Option 3'][type='checkbox']“” is selected)
6) selectRadioButton(create a “for” loop for element with selector “.w3-check[type=radio']”, within loop check that checkbox is not selected, then click on it and check that it is selected, then click againThen via getElements check that “option 3” is not selected, then click on it and check then element with css “".w3-check[value='Option 3'][type=radio']“” is selected)
7) chooseDateViaCalendarcopy-paste for results:
Calendar cal = Calendar.getInstance();  //    get today date
cal.add(Calendar.MONTH, -10);
String result = new SimpleDateFormat("MM/15/yyyy").format(cal.getTime());  //    go back 10 month
Find element by id “vfb-8”, check its value, click on it
Find element by id “ui-datepicker-div”, create a for loop with clicking on item with className “ui-datepicker-prev”
Select date 15 )via clicking on item with xpath “//a[text()='15']”, check value of “vfb-8” against results above
8) chooseDateViaTextBoxFind element by id “vfb-8”, check its valueClear the element, send keys as String "12/15/2014“, check value of element against send String.
9) selectOptionByText (check text of selected item of Select (with id “vfb-12”) via “getFirstSelectedOption()”, select by text “Option 2”, check the selected item text is “Option 2”)
10) selectOptionByIndex (check text of selected item of Select (with id “vfb-12”) via “getFirstSelectedOption()”, select by index 1, check the selected item text is “Option 1”)
11) selectOptionByValue(check text of selected item of Select (with id “vfb-12”) via “getFirstSelectedOption()”, select by value “value3”, check the selected item text is “Option 3”)

Push all your changes to git

All implementation: [Sample4.java](../master/src/selenium/sample/Sample4.java)

### Activity 5
Create new “Sample5.java”

Note pages to use “Page Examples” -> “Alert and pop-ups” (https://kristinek.github.io/test-sample/examples/al_and_pu) and “Page Examples” -> “Alerted page” (https://kristinek.github.io/test-sample/examples/al_p)

Create a  new test method:
1) alertOnOpeningPage (open “Alerted page”, catch alert, check the text of alert, accept alert, check heading of the page)
2) alertOnclickingButton (open “Alert and pop-ups”, click on element with className “w3-red”, catch alert, check its text, accept it, check text of element with id “textForAlerts”)
3) popUpConform (open “Alert and pop-ups”, click on element with className “w3-teal”, catch alert, check its text, accept it, check text of element with id “textForAlerts”)
4) popUpDeny (open “Alert and pop-ups”, click on element with className “w3-teal”, catch alert, check its text, deny it, check text of element with id “textForAlerts”)
5) popUpEnterNumber (open “Alert and pop-ups”, click on element with className “w3-khaki”, catch alert, check its text, send a number as a String via sendKeys and accept alert, check text of element with id “textForAlerts”)

Push all your changes to git

All implementation: [Sample5.java](../master/src/selenium/sample/Sample5.java)

### Task 1
Create new “FormSample.java” for page”Tasks -> Form Task” (https://kristinek.github.io/test-sample/tasks/task1) with methods:
1) errorOnNumberTooSmall
// TODO: enter number which is too small, check that correct error is seen
2) errorOnNumberTooBig
// TODO: enter number which is too big, check that correct error is seen
3) correctSquareRootWithoutRemainder
// TODO: enter a number between 50 and 100 digit in the input (square root of which doesn't have a remainder, e.g. 2 is square root of 4), then and press submit and check that correct no error is seen and check that square root is calculated correctly
4) correctSquareRootWithRemainder
// TODO: enter a number between 50 and 100 digit in the input (square root of which doesn't have a remainder, e.g. 1.732.. is square root of 3) and press submit, then check that correct no error is seen and check that square root is calculated correctly

Push all your changes to git

All implementation: [Task1.java](../master/src/selenium/tasks/Task1_FormSample.java)

### Activity 6
Create new “Sample6.java” 

Note pages to use “Page Examples” -> “Styles” (https://kristinek.github.io/test-sample/examples/st)

Create a  new test method:
1. styleChecks (which will check the css of element with xpath “h1” for “display”, “color”, “font-size”, “background-color”and checks css of element with xpath “//div[h1]” for “background-color”)

Push all your changes to git

All implementation: [Sample6.java](../master/src/selenium/sample/Sample6.java)

### Activity 7
Create new “Sample7.java”

Note pages to use “Page Examples” -> “Actions” (https://kristinek.github.io/test-sample/examples/act)

Create a  new test method:
1. navigateBack (which will check current url, click on element with css selector “a[title='Link 1']”, check current url, navigate back and check the url again)
2. navigateForward (which will check current url, click on element with css selector “a[title='Link 1']”, check current url, navigate back, check the url, navigate forward and doa final check of url)
3. refresh (which will check the url, get value of text box, send some keys to the text box, check that the text box value was changed, do a refresh, check the url and that the text box is now again with default value)

Push all your changes to git

All implementation: [Sample7.java](../master/src/selenium/sample/Sample7.java)

### Activity 8
#### Pre steps:
Getting libs for the drivers from git (run from "new_project" folder):
* git fetch
* git checkout origin/master -- lib/
* git add .
* git commit -m "message"
* git push --set-upstream origin branch_name

#### ToDo
Create new “Sample8.java”

Note pages to use “Home” (https://kristinek.github.io/test-sample/)

Create a new method:
1. pageCheck(with opening of “Home” page and checking text of header)

In class add a new String:
`   String libWithDriversLocation =  System.getProperty("user.dir") + "\\lib\\";` (after WebDriver definition)

Create a  new test method:
1. runningOnFirefox (with `System.setProperty("webdriver.gecko.driver", libWithDriversLocation + "geckodriver.exe");	driver = new FirefoxDriver();` then run pageCheck)
2. runningOnChrome (same as previously and then run pageCheck)
3. runningOnIE (with `System.setProperty("webdriver.ie.driver", libWithDriversLocation + "IEDriverServer.exe");	driver = new InternetExplorerDriver();` then run pageCheck)
4. runningOnPhantomJS (with `System.setProperty("phantomjs.binary.path", libWithDriversLocation + "phantomjs.exe"); driver = new PhantomJSDriver(); driver.manage().window().setSize(new Dimension(800, 600));` then run pageCheck and create a screenshot with `File scrFile = ((TakesScreenshot)driver).getScreenshotAs(OutputType.FILE); FileUtils.copyFile(scrFile, new File(System.getProperty("user.dir") + "\\screenshot.jpg"));`)


Push all your changes to git

All implementation: [Sample8.java](../master/src/selenium/sample/Sample8.java)


### Task 2
Create new “FormSample2.java” for page”Tasks -> Form Task” (https://kristinek.github.io/test-sample/tasks/task1) with:
1. Method:
      1. checkStyles(), which changes the color, background-color and font-size of items: "form header" (h2), "button", "text" (label), "text field" (input), then clicks on button and checks color, background-color and font-size of "error message" and that text field" (input) had changed color)
2. Test Method:
      1. OpenPageOnFirefox, which is testing checkStyles() using firefox
      2. OpenPageOnChromewhich, which is testing checkStyles() using chrome
      3. OpenPageOnPhantomJSwhich, which is testing checkStyles() using phantomJS

Push all your changes to git
