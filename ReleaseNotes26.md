

# SeleniumLibrary 2.6

The absolutely biggest new feature in SeleniumLibrary 2.6 is the support for testing [Flex and Flash applications](FlexTesting.md) ([Issue&nbsp;31](https://github.com/robotframework/SeleniumLibrary/issues/31)). That alone would have been more than enough for a new major release, but there are also several important fixes and nice features for "normal" web testing.

SeleniumLibrary 2.6 was released on Monday 2011-01-31. The installers are available on the [download page](http://code.google.com/p/robotframework-seleniumlibrary/downloads/list) and normal [installation instructions](InstallationInstructions.md) apply.

# Acknowledgments

Bastian helped us to understand why connection error messages from Jython were so poor ([Issue&nbsp;156](https://github.com/robotframework/SeleniumLibrary/issues/156)) which allowed to workaround the problem. He also reported the underlying bug into [Jython's issue tracker](http://bugs.jython.org/issue1697) and it has already been fixed.

Big thanks also to Mika Batsman for reporting problem with operating `<button>`s ([Issue&nbsp;157](https://github.com/robotframework/SeleniumLibrary/issues/157)) and providing great patch to it.

# List of all fixes and enhancements

| **ID** | **Type** | **Priority** | **Summary** |
|:-------|:---------|:-------------|:------------|
| [Issue&nbsp;31](https://github.com/robotframework/SeleniumLibrary/issues/31) | Enhancement | Critical     | Support for Flex and Flash |
| [Issue&nbsp;155](https://github.com/robotframework/SeleniumLibrary/issues/155) | Defect   | High         | `Go To` keyword causes XHR error with Firefox |
| [Issue&nbsp;171](https://github.com/robotframework/SeleniumLibrary/issues/171) | Defect   | High         | Two Firefox windows are opened when tests are run with the included profile |
| [Issue&nbsp;160](https://github.com/robotframework/SeleniumLibrary/issues/160) | Enhancement | High         | Upgrade Selenium Server 2.0 beta 1 (to fix e.g. `Delete All Cookies`) |
| [Issue&nbsp;170](https://github.com/robotframework/SeleniumLibrary/issues/170) | Enhancement | High         | Update demo to contain Flex examples and otherwise |
| [Issue&nbsp;156](https://github.com/robotframework/SeleniumLibrary/issues/156) | Defect   | Medium       | On Jython connecting to Selenium Server on localhost can fail without retrying and with bad error message |
| [Issue&nbsp;157](https://github.com/robotframework/SeleniumLibrary/issues/157) | Defect   | Medium       | Operating buttons created with `<button>` tag using visible text is not possible |
| [Issue&nbsp;164](https://github.com/robotframework/SeleniumLibrary/issues/164) | Defect   | Medium       | `Wait Until Page Loaded` requires timeout to be number in milliseconds |
| [Issue&nbsp;172](https://github.com/robotframework/SeleniumLibrary/issues/172) | Defect   | Medium       | `Radio Button Should Be Set To` and `Radio Button Should Not Be Selected` report failures incorrectly with IE8 |
| [Issue&nbsp;158](https://github.com/robotframework/SeleniumLibrary/issues/158) | Enhancement | Medium       | Table keywords should accept table locator as XPath too |
| [Issue&nbsp;161](https://github.com/robotframework/SeleniumLibrary/issues/161) | Enhancement | Medium       | All `Wait Until ...` keywords should use Selenium timeout by default |
| [Issue&nbsp;163](https://github.com/robotframework/SeleniumLibrary/issues/163) | Enhancement | Medium       | New `Element Should Be Enabled/Disabled` keywords |
| [Issue&nbsp;167](https://github.com/robotframework/SeleniumLibrary/issues/167) | Enhancement | Low          | `Get Window Names/Titles/Identifiers` should log what it returns |

Altogether 13 issues.