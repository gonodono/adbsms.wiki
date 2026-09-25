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

  The table ID for the row.

- #### `type`

  `INTEGER`

  The type of message.

  Possible values:

  <table>
    <tr>
      <td><code>all</code></td>
      <td><code>inbox</code></td>
      <td><code>sent</code></td>
      <td><code>draft</code></td>
      <td><code>outbox</code></td>
      <td><code>failed</code></td>
      <td><code>queued</code></td>
    </tr>
    <tr>
      <td align="center">0</td>
      <td align="center">1</td>
      <td align="center">2</td>
      <td align="center">3</td>
      <td align="center">4</td>
      <td align="center">5</td>
      <td align="center">6</td>
    </tr>
  </table>

- #### `thread_id`

  `INTEGER`

  The thread ID of the message.

- #### `address`

  `TEXT`

  The address of the other party.

- #### `date`

  `INTEGER` (long)

  The date the message was received.

- #### `date_sent`

  `INTEGER` (long)

  The date the message was sent.

- #### `read`

  `INTEGER` (boolean)

  Has the message been read?

- #### `seen`

  `INTEGER` (boolean)

  Has the message been seen by the user? The "seen" flag determines whether we
  need to show a notification.

- #### `status`

  `INTEGER`

  `TP-Status` value for the message, or -1 if no status has been received.

  Possible values:

  <table>
    <tr>
      <td><code>none</code></td>
      <td><code>complete</code></td>
      <td><code>pending</code></td>
      <td><code>failed</code></td>
    </tr>
    <tr>
      <td align="center">-1</td>
      <td align="center">0</td>
      <td align="center">32</td>
      <td align="center">64</td>
    </tr>
  </table>

- #### `subject`

  `TEXT`

  The subject of the message, if present.

- #### `body`

  `TEXT`

  The body of the message.

- #### `person`

  `INTEGER` (reference to item in `content://contacts/people`)

  The ID of the sender of the conversation, if present.

- #### `protocol`

  `INTEGER`

  The protocol identifier code.

- #### `reply_path_present`

  `BOOLEAN`

  Is the `TP-Reply-Path` flag set?

- #### `service_center`

  `TEXT`

  The service center (SC) through which to send the message, if present.

- #### `locked`

  `INTEGER` (boolean)

  Is the message locked?

- #### `sub_id`

  `INTEGER` (long)

  The subscription to which the message belongs to. Its value will be < 0 if the
  sub id cannot be determined.

- #### `error_code`

  `INTEGER`

  Error code associated with sending or receiving this message

- #### `creator`

  `TEXT`

  The identity of the sender of a sent message. It is usually the package name
  of the app which sends the message.

  **Note:** This column is read-only. It is set by the provider and can not be
  changed by apps.

### URIs

- `content://sms`
- `content://sms/inbox`
- `content://sms/sent`
- `content://sms/draft`
- `content://sms/outbox`
- `content://sms/conversations`

## Examples

Querying the main app's Provider for all SMS conversations/threads, returning
for each its thread ID and a short snippet of the latest message.

```
adb shell content query --uri content://adbsms/conversations --projection thread_id:snippet
```

Querying the minimal app's Provider for the SMS conversation/thread with ID 137,
returning for each message its ID and address.

```
adb shell content query --uri content://adbsms.min/conversations/137 --projection _id:address
```

<br />

## Documentation links

- [`android.provider.BaseColumns`][BaseColumns]
- [`android.provider.Telephony.TextBasedSmsColumns`][TextBasedSmsColumns]
- [`android.provider.Telephony.Sms`][Sms]
- [`android.provider.Telephony.Sms.Conversations`][Conversations]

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
[TextBasedSmsColumns]:
  https://developer.android.com/reference/android/provider/Telephony.TextBasedSmsColumns
[Sms]: https://developer.android.com/reference/android/provider/Telephony.Sms
[Conversations]:
  https://developer.android.com/reference/android/provider/Telephony.Sms.Conversations
