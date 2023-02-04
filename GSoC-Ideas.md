# Ideas list for GSoC contributors

If you're reading this, then you may be interested in contributing to Clipboard! See below for some great things that Clipboard could use.

## Better tests

Clipboard currently has some basic tests to test functionality. Unfortunately, because they're so basic, these only catch the biggest bugs out there. What would be great is if Clipboard had more functional tests as well as unit tests to test the code itself. Although we were thinking of using Catch2 because it's really simple, we're not sure if the code is ready for unit testing yet.

## More advanced features

Clipboard currently has all the basic features you'd expect like cut, copy, and paste. Unfortunately, more advanced features like clipboard editing require some more work to implement, and others like clipboard history need a clever implementation.

## Better user experience

Clipboard prioritizes user experience above everything else. However, there hasn't been much real-world testing of this user experience so far. Additional pairs of eyes would be a boon to making Clipboard easier for more people to use.

## More packaging

Clipboard is only in a couple package managers right now. Unfortunately, because each packaging system has its own special system, we haven't had much time to make lots of different Clipboard packages, much less submit and maintain them. For example, we could have an AppImage package for older systems without the required libraries.

## Fixed compiler bugs

Because Clipboard lives on the bleeding edge of the C++ language, we've encountered a few compiler bugs for certain platforms. If we could work around these bugs or eliminate them completely, then this might not just benefit the Clipboard project but rather the compilers as a whole.

## More Actions

Clipboard uses GitHub Actions for CI builds. Because we want to ensure that Clipboard works on any platform that supports a certain C++ standard, we need lots of different Actions to get an idea of what platforms are up to this task, and this is a tricky task.

## Thorough documentation

Clipboard currently has documentation available on the GitHub Wiki. Additionally, there is a Clipboard website on GitHub Pages. Both of these could use more thoughtful documentation, and the website in particular could use some design work to be as polished as it can be.