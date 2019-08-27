# Error error: lto-wrapper failed during verify or upload
This is a known GCC compiler issue in some Arduino boards versions like "Arduino AVR boards version 1.6.23"
Downgrading the boards version to 1.6.22 will solve the problem.
- Select Tools|Board|Boards Manager from the menu
- select Arduino AVR boards Built-in by Arduino
- select version 1.6.22 and select install
Try to upload again.
# The reported RPM is reported (very) to high above some point
I can reproduce this on my mini lathe, but not using the spindle simulation program. It probably has something to do with the index pulse width. Still working on it!