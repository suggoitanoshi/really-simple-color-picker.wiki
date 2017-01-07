# Initial findings

https://travis-ci.org/Ryanz12/really-simple-color-picker/builds/188852619

https://clbin.com/hUtU2

Status: Red

## File types

Which file extensions did you enable linting, and which bears were used?

| Ext.  | Bears used
| ----- | -----------
| .*    | InvalidLinkBear, FilenameBear, coalaBear
| .yml  | YAMLLintBear, LineLengthBear
| .json | JSONFormatBear, LineLengthBear
| .css  | CSSLintBear
| .md   | LineLengthBear, MarkdownBear
| .html | BootLintBear, LineLengthBear, HTMLLintBear
| .js   | JSComplexityBear, JSHintBear

Which file types are not supported? none

Which file types had errors? All of the file types listed above (.yml, .json, .css, .md, .html, .js, and .*)

## Errors
 
Below is a portion to the errors, which is very long

    |    | [NORMAL] FilenameBear:

    |    | Filename does not follow snake naming-convention.

    |----|    | a/js/jquery.colorPicker.min.js

    |    |++++| b/js/jquery.color_picker.min.js

    [INFO][13:44:48] Applied 'ShowPatchAction' on 'js/jquery.colorPicker.min.js' from 'FilenameBear'.

    |    | [NORMAL] FilenameBear:

    |    | Filename does not follow snake naming-convention.

    |----|    | a/js/jquery.colorPicker.js

    |    |++++| b/js/jquery.color_picker.js

    [INFO][13:44:48] Applied 'ShowPatchAction' on 'js/jquery.colorPicker.js' from 'FilenameBear'.

    [WARNING][13:44:48] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

    .travis.yml

    |   9| •••cat•.coafile•|•curl•-F•'clbin=<-'•https://clbin.com•2>/dev/null;

    |    | [NORMAL] InvalidLinkBear:

    |    | Broken link - unable to connect to https://clbin.com (HTTP Error: 404)

    |    | [NORMAL] FilenameBear:

    |    | Filename does not follow snake naming-convention.

    |----|    | a/css/colorPicker.css

    |    |++++| b/css/color_picker.css

    [INFO][13:44:48] Applied 'ShowPatchAction' on 'css/colorPicker.css' from 'FilenameBear'.

    [WARNING][13:44:49] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

    README.md

    |  98| *•[Readability](https://www.readability.com/publishers/tools)

    |    | [NORMAL] InvalidLinkBear:

    |    | Broken link - unable to connect to https://www.readability.com/publishers/tools (HTTP Error: 404)

    [WARNING][13:44:53] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

    [WARNING][13:44:53] Selected default action 'ShowPatchAction' for bear 'InvalidLinkBear' is not applicable. Action not applied.

    demo.html

    |   2| ••••••••"http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">

    |    | [MAJOR] InvalidLinkBear:

    |    | Broken link - unable to connect to http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd

    demo.html

    |   3| <html•xmlns="http://www.w3.org/1999/xhtml"•xml:lang="en"•lang="en">

    |    | [MAJOR] InvalidLinkBear:

    |    | Broken link - unable to connect to http://www.w3.org/1999/xhtml

    Executing section yaml...

    Executing section json...

    |    | [NORMAL] JSONFormatBear:

    |    | This file can be reformatted by sorting keys and following indentation.

    |----|    | /app/bower.json

    |    |++++| /app/bower.json

    |   1|   1| {

    |   2|    |-  "name": "really-simple-colorpicker",

    |   3|    |-  "main": [

    |   4|    |-    "./js/jquery.colorPicker.js",

    |   5|    |-    "./css/colorPicker.css"

    |   6|    |-  ],

    |   7|    |-  "ignore": [

    |   8|    |-    "demo.html",

    |   9|    |-    "screenshot.png"

    |  10|    |-  ],

    |  11|    |-  "dependencies": {

    |  12|    |-    "jquery": ">= 1.2.6"

    |  13|    |-  }

    |  14|    |-}

    |    |   2|+    "name": "really-simple-colorpicker",

    |    |   3|+    "main": [

    |    |   4|+        "./js/jquery.colorPicker.js",

    |    |   5|+        "./css/colorPicker.css"

    |    |   6|+    ],

    |    |   7|+    "ignore": [

    |    |   8|+        "demo.html",

    |    |   9|+        "screenshot.png"

    |    |  10|+    ],

    |    |  11|+    "dependencies": {

    |    |  12|+        "jquery": ">= 1.2.6"

    |    |  13|+    }

    |    |  14|+}

    [INFO][13:44:53] Applied 'ShowPatchAction' on 'bower.json' from 'JSONFormatBear'.

    [WARNING][13:44:53] Selected default action 'ShowPatchAction' for bear 'LineLengthBear' is not applicable. Action not applied.

    |    | [NORMAL] JSONFormatBear:

    |    | This file can be reformatted by sorting keys and following indentation.

    |----|    | /app/package.json

    |    |++++| /app/package.json

    |   1|   1| {

    |   2|    |-  "name": "really-simple-colorpicker",

    |   3|    |-  "main": "./js/jquery.colorPicker.js",

    |   4|    |-  "ignore": [

    |   5|    |-    "demo.html",

    |   6|    |-    "screenshot.png"

    |   7|    |-  ],

    |   8|    |-  "dependencies": {

    |   9|    |-    "jquery": ">= 1.2.6"

    |  10|    |-  },

    |  11|    |-  "description": "This is a very minimal, yet robust Color Picker based on jQuery.",

    |  12|    |-  "version": "1.0.0",

    |  13|    |-  "scripts": {

    |  14|    |-    "test": "echo \"Error: no test specified\" && exit 1"

    |  15|    |-  },

    |  16|    |-  "repository": {

    |  17|    |-    "type": "git",

    |  18|    |-    "url": "git+https://github.com/laktek/really-simple-color-picker.git"

    |  19|    |-  },

    |  20|    |-  "author": "laktek",

    |  21|    |-  "license": "ISC",

    |  22|    |-  "bugs": {

    |  23|    |-    "url": "https://github.com/laktek/really-simple-color-picker/issues"

    |  24|    |-  },

    |  25|    |-  "homepage": "https://github.com/laktek/really-simple-color-picker#readme"

    |    |   2|+    "name": "really-simple-colorpicker",

    |    |   3|+    "main": "./js/jquery.colorPicker.js",

    |    |   4|+    "ignore": [

    |    |   5|+        "demo.html",

    |    |   6|+        "screenshot.png"

    |    |   7|+    ],

    |    |   8|+    "dependencies": {

    |    |   9|+        "jquery": ">= 1.2.6"

    |    |  10|+    },

    |    |  11|+    "description": "This is a very minimal, yet robust Color Picker based on jQuery.",

    |    |  12|+    "version": "1.0.0",

    |    |  13|+    "scripts": {

    |    |  14|+        "test": "echo \"Error: no test specified\" && exit 1"

    |    |  15|+    },

    |    |  16|+    "repository": {

    |    |  17|+        "type": "git",

    |    |  18|+        "url": "git+https://github.com/laktek/really-simple-color-picker.git"

    |    |  19|+    },

    |    |  20|+    "author": "laktek",

    |    |  21|+    "license": "ISC",

    |    |  22|+    "bugs": {

    |    |  23|+        "url": "https://github.com/laktek/really-simple-color-picker/issues"

    |    |  24|+    },

    |    |  25|+    "homepage": "https://github.com/laktek/really-simple-color-picker#readme"

    |  26|  26| }


#Autofixes


##clbin  
[sans-whitespace.diff](https://clbin.com/8IeWl) [with-whitespace.diff](https://clbin.com/GGvrP)

##coala-ci-patches branch  
[sans-whitespace.diff](https://github.com/Ryanz12/really-simple-color-picker/blob/coala-ci-patches/sans-whitespace.diff) [with-whitespace.diff](https://github.com/Ryanz12/really-simple-color-picker/blob/coala-ci-patches/with-whitespace.diff)  


For autofixed problem, there is filename which were renamed to follow snake naming-convention. JSON is fixed by sorting keys and following indentation. There is also many links that points to 404 pages, so that gets autofixed too. Some links are also redirected to https, so that's fixed. Then, for css errors, there are rules that's not ordered alphabetically, selectors that are overqualified, `!important` usages, then markdowns are fixed to "comply to the set style". Lastly, lines that are longer than allowed.

# Manual lint removal results

https://travis-ci.org/Ryanz12/really-simple-color-picker/builds/189812632

Diff links  
https://github.com/Ryanz12/really-simple-color-picker/commit/1bed7c695e0f26dffbc91c6c456f4f5af5cb8752
https://github.com/Ryanz12/really-simple-color-picker/commit/bcdfc6ce5bb90a7b5c9d8ef29db8aacb8fea2675
https://github.com/Ryanz12/really-simple-color-picker/commit/b5cd94a63edb5402cabe987a26091086fd2ff6ce

Status: Red

## File types

Which file types did you succeed to lint (clean)? .html, .js, .md, .json

Which file types still have errors? .css

Which bears still report errors? CSSLintBear

## Analysis

CSSLintBear says that "using width/height/padding with border can sometimes make elements larger than you expect". I believe this is only a reminder, but there is no settings to disable this message.

## Error log
```
css/colorPicker.css

|   3| ••border:•1px•solid•#ccc;

|    | [NORMAL] CSSLintBear:

|    | Using height with border can sometimes make elements larger than you expect. (box-model)
```
and other similar errors that refers to box-model