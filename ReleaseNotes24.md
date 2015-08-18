

# SeleniumLibrary 2.4

SeleniumLibrary 2.4 was released 2010-05-27.

This release started out as a bug fix release, targeting a fix for [Issue&nbsp;107](https://github.com/robotframework/SeleniumLibrary/issues/107). But while working on it, the team found that it should address also some other problems and ended up with many new features that made their way into this release, notably the new table related keywords a new way to upload files.

## Acknowledgments

Andreas Ebbert-Karroum has made major contributions to this release and as a consequence of that, has been promoted to an owner of the SeleniumLibrary project. No more special acknowledgements after this release for you Andreas :)

Thanks also to Radek Wierzbicki for implementing support for remote files when using `Choose File` keyword ([Issue&nbsp;108](https://github.com/robotframework/SeleniumLibrary/issues/108))

Thanks to everyone who has submitted enhancement requests and bug reports.


## List of all fixes and enhancements

| **ID** | **Type** | **Priority** | **Summary** |
|:-------|:---------|:-------------|:------------|
| [Issue&nbsp;107](https://github.com/robotframework/SeleniumLibrary/issues/107) | Defect   | High         | Handling errors when the message contains Unicode characters fails on Python/Jython < 2.6 |
| [Issue&nbsp;27](https://github.com/robotframework/SeleniumLibrary/issues/27) | Enhancement | High         | Keywords for checking and getting table content |
| [Issue&nbsp;110](https://github.com/robotframework/SeleniumLibrary/issues/110) | Enhancement | High         | Switch version control from Subversion to Merqurial |
| [Issue&nbsp;114](https://github.com/robotframework/SeleniumLibrary/issues/114) | Enhancement | High         | Support Firefox 3.6 |
| [Issue&nbsp;95](https://github.com/robotframework/SeleniumLibrary/issues/95) | Defect   | Medium       | Clicking a link inside frame does not work in IE |
| [Issue&nbsp;109](https://github.com/robotframework/SeleniumLibrary/issues/109) | Defect   | Medium       | `Go Back` keyword should wait until page is loaded |
| [Issue&nbsp;108](https://github.com/robotframework/SeleniumLibrary/issues/108) | Enhancement | Medium       | Support for using remote files with `Choose File` |
| [Issue&nbsp;117](https://github.com/robotframework/SeleniumLibrary/issues/117) | Enhancement | Medium       | Add Link to Selenium Documentation in API-Documentation for Keyword CallSeleniumApi |
| [Issue&nbsp;97](https://github.com/robotframework/SeleniumLibrary/issues/97) | Documentation | Medium       | Document that opening multiple browsers does not work with IE |
| [Issue&nbsp;105](https://github.com/robotframework/SeleniumLibrary/issues/105) | Defect   | Low          | Improve `Element Should Contain` fail message |
| [Issue&nbsp;96](https://github.com/robotframework/SeleniumLibrary/issues/96) | Documentation | Low          | Document that `Press Key` does not work with IE |

Altogether 11 issues.