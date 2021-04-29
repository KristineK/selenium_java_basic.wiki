1. Clone Project:
  ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/git_clone.png?raw=true "setup git_clone")
  ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/git_clone_selenium.png?raw=true "setup git_clone_selenium")

2. Import setting:
  ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/import_1.png?raw=true "setup initial")
  ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/import_2.png?raw=true "setup initial")
  ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/import_3.png?raw=true "setup initial")
3. In IDEA check in project structure, that:
  ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/initial.png?raw=true "setup initial")
   * Project has Project SDK: 1.8 with java level 8 and output folder out
   ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/project_settings.png?raw=true "project_settings")
   * Modules has "new_project" with "src" folder selected as "Sources"
   ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/add_lib.png?raw=true "add_lib")
   ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/lib_hamcrest_selected.png?raw=true "lib_hamcrest_selected")
   ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/lib_hamcrest_added.png?raw=true "lib_hamcrest_added")
   ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/lib_junit_select.png?raw=true "lib_junit_select")
   ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/lib_junit_added.png?raw=true "lib_junit_added")
   ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/lib_selenium_select.png?raw=true "lib_selenium_select")
   ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/setup/lib_selenium_added.png?raw=true "lib_selenium_added")
   * Libraries has all the jars from "lib" folder:
     * hamcrest-core-1.3
     * junit-4.12
     * selenium-server-standalone-3.4.0
   ![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/git/git_pull.png?raw=true "git pull via IDEA")

## When executing tests I see an error that I have version of Chrome XX, but driver supports Chrome YY

![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/chromedriver_version_error.png?raw=true "chrome driver error")


[Check your Chrome version (if link doesn't work google "chrome version check")](https://support.google.com/chrome/answer/95414)
Then go to [chrome driver download site (again if link doesn't work google "download chromedriver")](https://chromedriver.chromium.org/downloads) and download the version of driver which is correct for your browser version, which you checked before. 
Move replace the existing chrome driver in the `lib` folder with the one you just downloaded.



## In case you are running it on Mac
And you see error ""chromedriver" cannot be opened because the developer cannot be verified":

![Alt text](https://github.com/KristineK/selenium_java_basic/blob/master/img/mac_error.png?raw=true "mac error")

Open terminal, go into the "project folder"/lib. (So if you cloned it to /Users/username/code/selenium_java_basic, do:

`cd /Users/username/code/selenium_java_basic/lib`

And then execute:

`xattr -d com.apple.quarantine chromedriver`


