Welcome to the PakistanX edx-platform wiki!
Following are the changes that we've made in the core code, writing here for documentation purposes so that during the upgrade these changes are easily trackable.


***
**1. [EDE-1394](https://edlyio.atlassian.net/browse/EDE-1394) Fixing courseware navbar scrolling issue**

**Reason**: We can not avoid it because this issue can only be handled from where the event is triggered and it is in the core JS file.

**File path**: `common/lib/xmodule/xmodule/js/src/sequence/display.js` Line number 287

**Link to PR**: [Link to PR](https://github.com/PakistanX/edx-platform/pull/22)

**2. [EDE-1376](https://edlyio.atlassian.net/browse/EDE-1376) Customize success message on password reset form**

**Reason**: We can not avoid this core change because the password reset screen success message can only be handled from where the event is triggered and it is in the core JS file.

**File path**: `lms/static/js/student_account/views/LoginView.js` Line number 148-149

**Link to PR**: [Link to PR](https://github.com/PakistanX/edx-platform/pull/23)
***

