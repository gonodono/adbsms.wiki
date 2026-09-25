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

- #### `thread_id`

  `INTEGER` (long)

  The thread ID of the message.

- #### `date`

  `INTEGER` (long)

  The date the message was received.

- #### `date_sent`

  `INTEGER` (long)

  The date the message was sent.

- #### `msg_box`

  `INTEGER`

  The box which the message belongs to, e.g. `inbox`.

  Possible values:

  <table>
    <tr>
      <td><code>all</code></td>
      <td><code>inbox</code></td>
      <td><code>sent</code></td>
      <td><code>drafts</code></td>
      <td><code>outbox</code></td>
      <td><code>failed</code></td>
    </tr>
    <tr>
      <td align="center">0</td>
      <td align="center">1</td>
      <td align="center">2</td>
      <td align="center">3</td>
      <td align="center">4</td>
      <td align="center">5</td>
    </tr>
  </table>

- #### `read`

  `INTEGER` (boolean)

  Has the message been read?

- #### `seen`

  `INTEGER` (boolean)

  Has the message been seen by the user? The "seen" flag determines whether we
  need to show a new message notification.

- #### `text_only`

  `INTEGER` (boolean)

  Does the message have only a text part (can also have a subject) with no
  picture, slideshow, sound, etc. parts?

- #### `m_id`

  `TEXT`

  The `Message-ID` of the message.

- #### `sub`

  `TEXT`

  The subject of the message, if present.

- #### `sub_cs`

  `INTEGER`

  The character set of the subject, if present.

- #### `ct_t`

  `TEXT`

  The `Content-Type` of the message.

- #### `ct_l`

  `TEXT`

  The `Content-Location` of the message.

- #### `exp`

  `INTEGER` (long)

  The expiry time of the message.

- #### `m_cls`

  `TEXT`

  The class of the message.

- #### `m_type`

  `INTEGER`

  The type of the message defined by MMS spec.

- #### `v`

  `INTEGER`

  The version of the specification that this message conforms to.

- #### `m_size`

  `INTEGER`

  The size of the message.

- #### `pri`

  `INTEGER`

  The priority of the message.

- #### `rr`

  `INTEGER` (boolean)

  The `read-report` of the message.

- #### `rpt_a`

  `INTEGER` (boolean)

  Is read report allowed?

- #### `resp_st`

  `INTEGER`

  The `response-status` of the message.

- #### `st`

  `INTEGER`

  The `status` of the message.

- #### `tr_id`

  `TEXT`

  The `transaction-id` of the message.

- #### `retr_st`

  `INTEGER`

  The `retrieve-status` of the message.

- #### `retr_txt`

  `TEXT`

  The `retrieve-text` of the message.

- #### `retr_txt_cs`

  `INTEGER`

  The character set of the retrieve-text.

- #### `read_status`

  `INTEGER`

  The `read-status` of the message.

- #### `ct_cls`

  `INTEGER`

  The `content-class` of the message.

- #### `d_rpt`

  `INTEGER`

  The `delivery-report` of the message.

- #### `d_tm`

  `INTEGER`

  The `delivery-time` of the message.

- #### `resp_txt`

  `TEXT`

  The `response-text` of the message.

- #### `locked`

  `INTEGER` (boolean)

  Is the message locked?

- #### `sub_id`

  `INTEGER` (long)

  The subscription to which the message belongs to. Its value will be < 0 if the
  sub id cannot be determined.

- #### `creator`

  `TEXT`

  The identity of the sender of a sent message. It is usually the package name
  of the app which sends the message.

  **Note:** This column is read-only. It is set by the provider and can not be
  changed by apps.

### URIs

- `content://mms`
- `content://mms/inbox`
- `content://mms/sent`
- `content://mms/drafts`
- `content://mms/outbox`
- `content://mms/part`
- `content://mms/rate`
- `content://mms/report-request`
- `content://mms/report-status`

## Examples

Querying the main app's Provider for all MMS (and RCS, if available), returning
for each its ID and box type.

```
adb shell content query --uri content://adbmms --projection _id:msg_box
```

## Documentation links

- [`android.provider.BaseColumns`][BaseColumns]
- [`android.provider.Telephony.BaseMmsColumns`][BaseMmsColumns]
- [`android.provider.Telephony.Mms`][Mms]

Further relevant interfaces and classes are listed in the left-hand sidebar on
the above site.

<br />

---

<sub>Portions of this page are reproduced from
https://developer.android.com/reference/, created and shared by the Android Open
Source Project, licensed under the
[Apache License, Version 2.0](http://www.apache.org/licenses/LICENSE-2.0).</sub>

[BaseColumns]:
  https://developer.android.com/reference/android/provider/BaseColumns
[BaseMmsColumns]:
  https://developer.android.com/reference/android/provider/Telephony.BaseMmsColumns
[Mms]: https://developer.android.com/reference/android/provider/Telephony.Mms
