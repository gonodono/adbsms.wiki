Please use the sidebar to the right to navigate.

This wiki is mostly information pulled from the source code and documentation,
reorganized and reformatted for CLI users. To wit, nonessentials like class
structures and variable declarations have been stripped, since they're not used
at all in `adb`; only the values matter.

Additionally, items are generally in the same arrangement as in the source code,
as developers tend to group and order things by relevance and importance, which
is more helpful for casual users. The official published documentation, on the
other hand, is all alphabetized, so you end up with, for example, SMS's `type`
column buried at the bottom even though it's clearly a fundamental property.

Please note that these pages are merely loose guides, not definitive listings,
and they may disagree markedly with some real world environments. I'm not sure
of the CTS requirements for the SMS and MMS APIs, but they don't seem to be
terribly strict, so on top of the variations between Android versions, some
manufacturers may have wildly different schema or access points.

## Source links

`Telephony` is whence most of the wiki's info comes, basically a bunch of string
and integer constants.

- [`android.provider.Telephony`][Telephony]

The Provider classes handle the request processing and database operations.

- [`com.android.providers.telephony.SmsProvider`][SmsProvider]
- [`com.android.providers.telephony.MmsProvider`][MmsProvider]
- [`com.android.providers.telephony.MmsSmsProvider`][MmsSmsProvider]

[Telephony]:
  https://android.googlesource.com/platform/frameworks/base/+/refs/heads/main/core/java/android/provider/Telephony.java
[SmsProvider]:
  https://android.googlesource.com/platform/packages/providers/TelephonyProvider/+/master/src/com/android/providers/telephony/SmsProvider.java
[MmsProvider]:
  https://android.googlesource.com/platform/packages/providers/TelephonyProvider/+/master/src/com/android/providers/telephony/MmsProvider.java
[MmsSmsProvider]:
  https://android.googlesource.com/platform/packages/providers/TelephonyProvider/+/master/src/com/android/providers/telephony/MmsSmsProvider.java
