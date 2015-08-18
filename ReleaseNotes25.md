

# SeleniumLibrary 2.5

When the development of this SeleniumLibrary release started, it was labeled 2.4.1 and the idea was to just have a quick bug fix release for the [previous](ReleaseNotes24.md) release. In the end the amount of new keywords and other exciting new functionality made it clear that this release deserves label 2.5.

SeleniumLibrary 2.5 was released on Tuesday 2010-11-16. The installers are available on the [download page](http://code.google.com/p/robotframework-seleniumlibrary/downloads/list).

# Most important features

## Automatic screenshot on failure

The library will automatically take a screenshot whenever another keyword from the library fails. It is possible to use also some other action or disable this feature altogether. For more information see [Issue&nbsp;139](https://github.com/robotframework/SeleniumLibrary/issues/139) and the Importing section in the [library documentation](LibraryDocumentation.md).

## Custom Firefox profile

The library uses a custom Firefox profile with automation friendly customization. For more information see [Issue&nbsp;151](https://github.com/robotframework/SeleniumLibrary/issues/151) and a [separate wiki page](CustomFirefoxProfile.md) that explains also how to use your own custom profiles.

## Installation via `easy_install`

It is possible to install SeleniumLibrary with Python's [easy\_install](http://packages.python.org/distribute/easy_install.html) package management tool ([Issue&nbsp;143](https://github.com/robotframework/SeleniumLibrary/issues/143)). If you have `easy_install` installed, all you need to do is run command `easy_install robotframework-seleniumlibrary`.

## Lot of new keywords

This release contains altogether 10 new keywords. See the list of issues below for details.

# Backwards incompatible changes

A consequence of using a custom Firefox profile by default is that possible customization in the system default profile are not taken into account. The wiki page [explaining custom profiles](CustomFirefoxProfile.md) also explains how to force using the default profile.

# Acknowledgments

Big thanks for Robert Spielmann from [codecentric](http://www.codecentric.de) for implementing, with tests and documentation, several new keywords ([Issue&nbsp;118](https://github.com/robotframework/SeleniumLibrary/issues/118), [Issue&nbsp;136](https://github.com/robotframework/SeleniumLibrary/issues/136), [Issue&nbsp;137](https://github.com/robotframework/SeleniumLibrary/issues/137), [Issue&nbsp;144](https://github.com/robotframework/SeleniumLibrary/issues/144)), and helping with documentation ([Issue&nbsp;127](https://github.com/robotframework/SeleniumLibrary/issues/127), [Issue&nbsp;140](https://github.com/robotframework/SeleniumLibrary/issues/140)) and other tasks. Robert has been awarded with commit rights and is now considered one of the core developers of this library.

Additional thanks for user xieyanbo for great patch for [Issue&nbsp;138](https://github.com/robotframework/SeleniumLibrary/issues/138), and for the.real.pjeby for a tip how to resolve the `easy_install` bug ([Issue&nbsp;143](https://github.com/robotframework/SeleniumLibrary/issues/143)).

# List of all fixes and enhancements

| **ID** | **Type** | **Priority** | **Summary** |
|:-------|:---------|:-------------|:------------|
| [Issue&nbsp;143](https://github.com/robotframework/SeleniumLibrary/issues/143) | Defect   | High         | Installation using Python's `easy_install` does not work |
| [Issue&nbsp;139](https://github.com/robotframework/SeleniumLibrary/issues/139) | Enhancement | High         | Take screenshot automatically on failure (and also allow using other actions) |
| [Issue&nbsp;151](https://github.com/robotframework/SeleniumLibrary/issues/151) | Enhancement | High         | Use independent Firefox profile with SeleniumLibrary by default |
| [Issue&nbsp;118](https://github.com/robotframework/SeleniumLibrary/issues/118) | Enhancement | Medium       | New `Mouse Over`, `Mouse Out`, `Mouse Down`, and `Mouse Up` keywords |
| [Issue&nbsp;122](https://github.com/robotframework/SeleniumLibrary/issues/122) | Enhancement | Medium       | `Execute Javascript` keyword should support executing JS file directly |
| [Issue&nbsp;136](https://github.com/robotframework/SeleniumLibrary/issues/136) | Enhancement | Medium       | New `Xpath Should Match X Times` keyword |
| [Issue&nbsp;137](https://github.com/robotframework/SeleniumLibrary/issues/137) | Enhancement | Medium       | New `Element Text Should Be`  keyword |
| [Issue&nbsp;138](https://github.com/robotframework/SeleniumLibrary/issues/138) | Enhancement | Medium       | `Confirm Action` keyword should return the message of javascipt confirmation  |
| [Issue&nbsp;142](https://github.com/robotframework/SeleniumLibrary/issues/142) | Enhancement | Medium       | New `Get List Items` keyword |
| [Issue&nbsp;144](https://github.com/robotframework/SeleniumLibrary/issues/144) | Enhancement | Medium       | New `Element Should (Not) Be Visible` keywords |
| [Issue&nbsp;146](https://github.com/robotframework/SeleniumLibrary/issues/146) | Enhancement | Medium       | New `Wait Until Page Loaded` keyword |
| [Issue&nbsp;147](https://github.com/robotframework/SeleniumLibrary/issues/147) | Enhancement | Medium       | `Page Should (Not) Contain` keywords should support disabling logging page source on failure |
| [Issue&nbsp;149](https://github.com/robotframework/SeleniumLibrary/issues/149) | Documentation | Medium       | Instructions to create custom Firefox profile |
| [Issue&nbsp;148](https://github.com/robotframework/SeleniumLibrary/issues/148) | Defect   | Low          | `Page Should Not Contain` keyword does not go through frames similarly as `Page Should Contain` |
| [Issue&nbsp;131](https://github.com/robotframework/SeleniumLibrary/issues/131) | Enhancement | Low          | Update Selenium Python API (selenium.py) to the latest version |
| [Issue&nbsp;154](https://github.com/robotframework/SeleniumLibrary/issues/154) | Enhancement | Low          | Add more aliases for `Open Browser` |
| [Issue&nbsp;127](https://github.com/robotframework/SeleniumLibrary/issues/127) | Documentation | Low          | Typo in the docs |
| [Issue&nbsp;140](https://github.com/robotframework/SeleniumLibrary/issues/140) | Documentation | Low          | Documentation of radio button related keywords doesn't explain how the buttons are located |
| [Issue&nbsp;141](https://github.com/robotframework/SeleniumLibrary/issues/141) | Documentation | Low          | Document that `(Un)Select From List` need to use new `Wait Until Page Loaded` keyword if waiting page load needed |

Altogether 19 issues.