# Mobile Testing Checklist

**Goal:** find problems that happen only on phones: interruptions, bad networks, permissions, small screens.

**Rule:** test on at least one real iPhone and one real Android phone. Simulators and emulators are useful, but they do not show everything.

**Download:** [mobile-testing-checklist.csv](mobile-testing-checklist.csv) opens in Excel, Google Sheets and Numbers. It has empty columns for the result, the bug ID and notes. On the file page, click **Download raw file**.

---

## When to use it

- Before a release of an iOS or Android app
- When a feature uses the camera, location, notifications or payments
- After an update of the minimum or latest supported OS version

## How to use it

1. Copy the checklist or download the CSV file.
2. Delete the checks that do not fit your product.
3. Start with **High**. Do **Medium** and **Low** if there is time.
4. Write Pass, Fail, Blocked or N/A for each check.
5. For every Fail, add a bug ID.

---

## The checklist

### Install and update

| ID | Check | What to look for | Priority |
|---|---|---|---|
| INST-01 | Install the app on a clean device | It opens without a crash and shows the first screen | High |
| INST-02 | Update from the previous store version | The user stays logged in and the data is still there | High |
| INST-03 | Delete and install again | Old data does not come back unless the product promises it | Medium |
| INST-04 | Open the app on the oldest supported OS version | No crash and no missing buttons | High |
| INST-05 | Install with little free storage | The message is clear | Low |

### Interruptions

| ID | Check | What to look for | Priority |
|---|---|---|---|
| INT-01 | Send the app to the background and come back | The same screen and the typed text are still there | High |
| INT-02 | Lock and unlock the phone in the middle of a form | Nothing is lost and nothing is sent twice | High |
| INT-03 | Get a phone call or an alarm | The app continues from the same place | Medium |
| INT-04 | Close the app from the app switcher during a save | Data is saved completely or not at all | High |
| INT-05 | Leave the app open longer than the session time | The user is asked to log in and does not see an empty screen | Medium |

### Network

| ID | Check | What to look for | Priority |
|---|---|---|---|
| NET-01 | Turn on airplane mode, then use the app | A clear message, no endless loading | High |
| NET-02 | Lose the connection when you tap Pay or Save | One order, one payment, and a clear status | High |
| NET-03 | Switch from Wi-Fi to mobile data | The action finishes or can be repeated safely | Medium |
| NET-04 | Use a slow connection | Loading is visible and buttons cannot be tapped twice | Medium |
| NET-05 | Get the connection back | The app updates without a restart | Medium |

### Permissions and notifications

| ID | Check | What to look for | Priority |
|---|---|---|---|
| PERM-01 | Refuse a permission (camera, location, notifications) | The app explains what does not work and still opens | High |
| PERM-02 | Allow it later in the phone settings | The feature works without a new install | Medium |
| PERM-03 | Tap a notification when the app is closed | It opens the right screen | High |
| PERM-04 | Tap a notification after logout | It does not show private data | High |
| PERM-05 | Change the time zone | Reminder and booking times are still right | Medium |

### Screen and input

| ID | Check | What to look for | Priority |
|---|---|---|---|
| UI-01 | Use a small phone and a large phone | No cut text, no buttons under the notch or the home bar | High |
| UI-02 | Open the keyboard on every form | It does not cover the active field or the main button | High |
| UI-03 | Use the largest system text size | Text is readable and buttons can be reached | Medium |
| UI-04 | Turn on dark mode | All text and icons are visible | Medium |
| UI-05 | Rotate the phone, if rotation is supported | The typed data stays | Low |
| UI-06 | Use the Android Back button or gesture | It goes to the expected screen and does not lose data without a warning | Medium |

### Accessibility

| ID | Check | What to look for | Priority |
|---|---|---|---|
| ACC-01 | Turn on VoiceOver (iOS) or TalkBack (Android) and finish the main flow | Every button has a name and the order makes sense | High |
| ACC-02 | Look for information shown only with color | There is also text or an icon | Medium |
| ACC-03 | Check small buttons and links | They are easy to tap and not too close to each other | Medium |

### Privacy and device

| ID | Check | What to look for | Priority |
|---|---|---|---|
| SEC-01 | Log out, then use Back | Private screens do not open | High |
| SEC-02 | Look at the app switcher preview on a screen with private data | Sensitive data is hidden if the product requires it | Medium |
| SEC-03 | Use the app for 15 minutes | The phone does not get hot and the battery does not drop fast | Low |

---

## Device plan

You cannot test every phone. Choose a small set for a reason:

| Device | Why |
|---|---|
| Newest iPhone with the latest iOS | Many users update quickly |
| Oldest supported iPhone | Slower, smaller screen, older iOS |
| Popular Android phone | Check your own analytics first |
| Low-cost Android phone | Less memory and a slower processor |

Write the model, OS version, app version and build number in every bug report.

## Example · Demo Booking App

| ID | Result | Notes |
|---|---|---|
| NET-02 | Fail | Lost the connection after Pay. The app showed an error, but the booking was created. A second tap created a second booking |
| PERM-01 | Pass | Location refused. The app asked for a postal code instead |
| UI-02 | Fail | The keyboard covers "Confirm booking" on a small phone |

**Lesson:** NET-02 is more serious than UI-02, because the user can pay twice.

---

## Common mistakes

- Testing only on your own phone with fast Wi-Fi.
- Testing only a new install and never an update.
- Writing "Android" in a bug report without the model and OS version.
- Reporting a simulator problem without a check on a real phone.
