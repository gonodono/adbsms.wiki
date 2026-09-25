<!--
Copyright 2026 Mike M.

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
-->

## API

### Columns

- #### `_id`

  `INTEGER` (long)

  The unique ID for a row.

- #### `transport_type`

  `TEXT`

  The column to distinguish SMS and MMS messages in query results.

### URIs

- `content://mms-sms`
- `content://mms-sms/conversations`
- `content://mms-sms/conversations/obsolete`
- `content://mms-sms/messages/byphone`
- `content://mms-sms/undelivered`
- `content://mms-sms/draft`
- `content://mms-sms/locked`
- `content://mms-sms/search`
- `content://mms-sms/pending`

## Examples

Querying the main app's Provider for all messages using the unpublished
`complete-conversations`, returning for each its ID and message format, i.e.,
`sms` or `mms`, the latter of which might also be RCS, if available.

```
adb shell content query --uri content://adbmms-sms/complete-conversations --projection _id:transport_type
```

Querying the minimal app's Provider for all messages involving the given phone
number, allowing for partial matches and lenient formatting.

```
adb shell content query --uri content://adbmms-sms.min/messages/byphone/1234567
```

## Documentation links

- [`android.provider.Telephony.MmsSms`][MmsSms]
- [`android.provider.Telephony.MmsSms.PendingMessages`][PendingMessages]

<br />

---

<sub>Portions of this page are reproduced from
https://developer.android.com/reference/, created and shared by the Android Open
Source Project, licensed under the
[Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0).</sub>

[MmsSms]:
  https://developer.android.com/reference/android/provider/Telephony.MmsSms
[PendingMessages]:
  https://developer.android.com/reference/android/provider/Telephony.MmsSms.PendingMessages
