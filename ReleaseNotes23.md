


# SeleniumLibrary 2.3.1

SeleniumLibrary 2.3.1 was released 2010-03-10.

The most important thing in the release is the upgrade of the embedded
Selenium Server to version 1.0.3, to fix [Issue&nbsp;60](https://github.com/robotframework/SeleniumLibrary/issues/60) and [Issue&nbsp;99](https://github.com/robotframework/SeleniumLibrary/issues/99). The 1.0.3
version of Selenium Server is three times the size of 1.0.1, which means that
SeleniumLibrary distribution also triples it's size, from ~5MB to ~15MB.

In addition to server upgrade some minor enhancements and bug fixes are
included.

## Acknowledgments

Thanks to everyone who submitted or commented on issues. Special thanks to
Andreas Ebbert-Karroum for sending patch to fix [Issue&nbsp;98](https://github.com/robotframework/SeleniumLibrary/issues/98) and to user jerry57
for testing [Issue&nbsp;60](https://github.com/robotframework/SeleniumLibrary/issues/60).

## List of all fixes and enhancements

| **ID** | **Type** | **Priority** | **Summary** |
|:-------|:---------|:-------------|:------------|
| [Issue&nbsp;98](https://github.com/robotframework/SeleniumLibrary/issues/98) | Defect   | High         | Parsing Selenium errors containing Unicode fails |
| [Issue&nbsp;99](https://github.com/robotframework/SeleniumLibrary/issues/99) | Enhancement | High         | Support Firefox 3.6 by updating the embedded Selenium Server to 1.0.3 version |
| [Issue&nbsp;60](https://github.com/robotframework/SeleniumLibrary/issues/60) | Defect   | Medium       | Open Browser fails to open Firefox 3.5.4 on OS X 10.6.1 |
| [Issue&nbsp;84](https://github.com/robotframework/SeleniumLibrary/issues/84) | Defect   | Medium       | Browser handling keywords do not honor timeout set in library import |
| [Issue&nbsp;100](https://github.com/robotframework/SeleniumLibrary/issues/100) | Enhancement | Medium       | Possibility to set log level to potentially big messages by `Page Should Contain` |
| [Issue&nbsp;101](https://github.com/robotframework/SeleniumLibrary/issues/101) | Documentation | Medium       | Document that `Capture Screenshot` doesn't create intermediate directories since 2.3 |

Altogether 6 issues.

# SeleniumLibrary 2.3

SeleniumLibrary 2.3 was released 2010-02-15.

The original plan was to have just a 2.2.3 minor release, but the high interest for new keywords and other enhancements/fixes turned this into a new major release.

## Acknowledgments

[Radek Wierzbicki](http://radekw.com) provided a patch to support custom element location strategies ([Issue&nbsp;59](https://github.com/robotframework/SeleniumLibrary/issues/59)), and wrote a [wiki page](jQueryElementSelectors.md) about how to use this new `Add Location Strategy` keyword to enable jQuery selectors. He has also written about this subject in [his blog](http://radekw.com/blog/2009/11/03/jquery-selectors-in-selenium).

[Andreas Ebbert-Karroum](http://blogs.karroum.de/andreas) created the original patch to support remote screenshots ([Issue&nbsp;89](https://github.com/robotframework/SeleniumLibrary/issues/89)), and helped testing also the new `Capture Page Screenshot` keyword ([Issue&nbsp;93](https://github.com/robotframework/SeleniumLibrary/issues/93)). He is probably just happy that his earlier blog post about [remote screenshots with SeleniumLibrary 2.2](http://blog.codecentric.de/en/2010/02/remote-screenshots-mit-selenium-und-dem-robot-framework/) is nowadays slightly outdated and taking remote screenshots works out-of-the-box.

Kai Hackemesser debugged a nasty socket leak problem on Jython ([Issue&nbsp;79](https://github.com/robotframework/SeleniumLibrary/issues/79)) that turned out to be a bug in the Selenium RC Python API ([issue 817](http://jira.openqa.org/browse/SRC-817) in the Selenium RC issue tracker). Kai also wrote the original patch fixing the issue.

Big thanks also to everyone else who submitted code, bug reports, feature requests, or otherwise helped making this great release.

## Backwards incompatible changes

Support for attribute syntax inherited from PamieLibrary (the previous web testing library for Robot Framework what was never open source) was removed ([Issue&nbsp;58](https://github.com/robotframework/SeleniumLibrary/issues/58)). It had already been deprecated in the 2.2 release.

## List of all fixes and enhancements

| **ID** | **Type** | **Priority** | **Summary** |
|:-------|:---------|:-------------|:------------|
| [Issue&nbsp;72](https://github.com/robotframework/SeleniumLibrary/issues/72) | Defect   | High         | `Wait Until Page Contains` doesn't always work |
| [Issue&nbsp;79](https://github.com/robotframework/SeleniumLibrary/issues/79) | Defect   | High         | Selenium Python API leaks sockets on Jython because connections to SeleniumServer are not closed explicitly |
| [Issue&nbsp;73](https://github.com/robotframework/SeleniumLibrary/issues/73) | Enhancement | High         | `Open Context Menu` keyword |
| [Issue&nbsp;74](https://github.com/robotframework/SeleniumLibrary/issues/74) | Enhancement | High         | Possibility to call Selenium API directly (`Call Selenium API` keyword) |
| [Issue&nbsp;80](https://github.com/robotframework/SeleniumLibrary/issues/80) | Enhancement | High         | `Get Element Attribute` keyword |
| [Issue&nbsp;70](https://github.com/robotframework/SeleniumLibrary/issues/70) | Defect   | Medium       | `Page Should (Not) Contain Button` keywords don't work with buttons created like `<input type="button">` |
| [Issue&nbsp;94](https://github.com/robotframework/SeleniumLibrary/issues/94) | Defect   | Medium       | IE doesn't support accessing images and links with relative `src` and `href` attributes |
| [Issue&nbsp;58](https://github.com/robotframework/SeleniumLibrary/issues/58) | Enhancement | Medium       | Deprecate PAMIE attribute syntax |
| [Issue&nbsp;59](https://github.com/robotframework/SeleniumLibrary/issues/59) | Enhancement | Medium       | `Add Location Strategy` keyword |
| [Issue&nbsp;63](https://github.com/robotframework/SeleniumLibrary/issues/63) | Enhancement | Medium       | `Wait until page contains element` keyword |
| [Issue&nbsp;68](https://github.com/robotframework/SeleniumLibrary/issues/68) | Enhancement | Medium       | `_SELENIUM_LOCATOR_PREFIXES` needs to be extensible |
| [Issue&nbsp;69](https://github.com/robotframework/SeleniumLibrary/issues/69) | Enhancement | Medium       | `Get matching xpath count` keyword |
| [Issue&nbsp;71](https://github.com/robotframework/SeleniumLibrary/issues/71) | Enhancement | Medium       | `Start Selenium Server` should use the port given to the library when it is taken into use |
| [Issue&nbsp;77](https://github.com/robotframework/SeleniumLibrary/issues/77) | Enhancement | Medium       | `Get Horizontal Position` and `Get Vertical Position` keywords |
| [Issue&nbsp;78](https://github.com/robotframework/SeleniumLibrary/issues/78) | Enhancement | Medium       | `Start Selenium Server` keyword should log the path to the Seleniun server log (and it's doc should have usage examples) |
| [Issue&nbsp;83](https://github.com/robotframework/SeleniumLibrary/issues/83) | Enhancement | Medium       | Possibility to give custom error message to `Wait For Condition` and `Wait Until Page Contains` keywords |
| [Issue&nbsp;85](https://github.com/robotframework/SeleniumLibrary/issues/85) | Enhancement | Medium       | `Go Back` keyword |
| [Issue&nbsp;89](https://github.com/robotframework/SeleniumLibrary/issues/89) | Enhancement | Medium       | Support for taking screenshots on remote systems to `Capture Screenshot` keyword |
| [Issue&nbsp;92](https://github.com/robotframework/SeleniumLibrary/issues/92) | Enhancement | Medium       | Possibility to use non-default selenium-server.jar with `Start Selenium Server` |
| [Issue&nbsp;93](https://github.com/robotframework/SeleniumLibrary/issues/93) | Enhancement | Medium       | `Capture Page Screenshot` keyword |
| [Issue&nbsp;65](https://github.com/robotframework/SeleniumLibrary/issues/65) | Documentation | Medium       | Bad example about using XPath in library documentation |
| [Issue&nbsp;76](https://github.com/robotframework/SeleniumLibrary/issues/76) | Documentation | Medium       | Document that if Selenium Server is restarted it may need to use different port |
| [Issue&nbsp;82](https://github.com/robotframework/SeleniumLibrary/issues/82) | Documentation | Medium       | Documentation enhancement do describe how to handle self signed certificates |
| [Issue&nbsp;41](https://github.com/robotframework/SeleniumLibrary/issues/41) | Enhancement | Low          | Remove deprecated `Shut Down (Selenium) Server` -> `Stop Selenium Server` |
| [Issue&nbsp;91](https://github.com/robotframework/SeleniumLibrary/issues/91) | Enhancement | Low          | Support for absolute paths as a custom location for `Capture Screenshot` |

Altogether 25 issues.