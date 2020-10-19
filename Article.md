## The times they are a changing
Changes are everywhere, change is the the only constant in life. Especially in our industry the change is a constant stream. What about the next major version of TYPO3, the next major PHP version. What do we have to do to keep up with all these changes? Normally, you should read all the [changelogs](https://docs.typo3.org/c/typo3/cms-core/master/en-us/), read the documentation, go to conferences or be part of an inner circle that is driving the innovation. This is really fun and you feel like a genius. But there are times you feel lazy or totally overwhelmed with all this constant stream or simply don’t have the time.

There are tools that keep track of the changes and that can help us to estimate the work that needs to be done to keep your code up-to-date. The install tool in the more recent TYPO3 versions (9 and 10) can show you which files and extensions are affected by the breaking changes and deprecations. Another tool that does this is [typo3can](https://github.com/tuurlijk/typo3scan). It's a commandline tool that can scan for, and report on, deprecations and breaking changes in TYPO3 versions 7 and up. 

That's great! So now you may have just discovered you need to go over 1200 files to implement namespaces (replacing the old t3lib_div classes). Or replace all instances of `@inject` annotations with proper inject methods in 500+ files. Some ide's like PHPStorm can help you to simplify these changes and can even do them across file trees. But for other changes a lot of manual boring labor is still required.

Wouldn’t it be great if we had a helping hand that would take away all the tedious work of changing our code base while keeping us informed about all the changes to stay up to date at the same time?

## Rector to the rescue


## Code examples
One or two examples of fixing real code segments from actual projects.

## Outlook
* Better coverage of breaking changes and deprecations.
* TYPO3 rector road map. Make use of a binary distribution that avoids library conflicts with your existing installation.

## We can use some help!
Help us create rectors for TYPO3. Here's is where you need to go to help out: slack / github / ?