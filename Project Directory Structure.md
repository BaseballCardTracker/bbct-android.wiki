Project Directory Structure
===========================

Directory structure of code in the Git repository for BBCT:

* swing        - Swing version of BBCT is here
* android      - Several Android projects are under this subdirectory
    - lite     - Lite edition of BBCT with ad banner
        + main     - Android project `bbct.android`
        + test     - Tests for `bbct.android package`
    - premium      - Premium edition of BBCT without ad banner
        + main     - Android project `bbct.android.premium`
        + test     - Tests for `bbct.android.premium`
    - common       - Library of code common between Lite and Premium editions
        + lib      - Android library project. Contains code that is used in both `bbct.android` and `bbct.android.premium`
        + main     - Bare bones Android project `bbct.android.common` used for testing the Android library project in `android common/lib`. This directory contains no Java code and only a few resource files which are needed to compile a complete Android app from the Android library project in `android/common/lib`.
        + test     - Tests for bbct.android.common. Note that these run against the Android project in android/common/main.