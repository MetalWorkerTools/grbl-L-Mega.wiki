### Error error: lto-wrapper failed during verify or upload
This is a known GCC compiler issue in some Arduino boards versions like "Arduino AVR boards version 1.6.23"
Downgrading the boards version to 1.6.22 or upgrade to arduino version 1.8.10 will solve the problem.

### The reported RPM is reported (very) to high above some RPM.  
I can reproduce this on my small lathe, but not on my mini lathe. It is caused by a bad encoder signal that was solved by using another (same type, different brand) encoder.