# API Negative Testing Checklist

**Goal:** check that an API refuses bad requests safely, with the right status code and a clear message.

**Rule:** a negative test has two parts: the response **and** the data. After a refused request, check that nothing was saved.

**Download:** [api-negative-testing-checklist.csv](api-negative-testing-checklist.csv) opens in Excel, Google Sheets and Numbers. It has empty columns for the result, the bug ID and notes. On the file page, click **Download raw file**.

---

## When to use it

- After the positive tests of an endpoint pass
- When validation, login or permission rules change
- Before the API is opened to a partner or a mobile app

**Only test an API that you are allowed to test.** Use a test environment and test data.

## How to use it

1. Copy the checklist or download the CSV file.
2. Delete the checks that do not fit your product.
3. Start with **High**. Do **Medium** and **Low** if there is time.
4. Write Pass, Fail, Blocked or N/A for each check.
5. For every Fail, add a bug ID.

---

## The checklist

### Required data and types

| ID | Check | What to look for | Priority |
|---|---|---|---|
| REQ-01 | Leave out each required field, one at a time | 4xx status, the message names the field | High |
| REQ-02 | Send null or an empty string in a required field | Refused, not saved as empty data | High |
| REQ-03 | Send the wrong type: text in a number field | 4xx, never 500 | High |
| REQ-04 | Send only spaces | Treated as empty if the field is required | Medium |
| REQ-05 | Send an unknown extra field | Ignored or refused, as the documentation says | Low |

### Values and limits

| ID | Check | What to look for | Priority |
|---|---|---|---|
| VAL-01 | Send values just below the minimum and just above the maximum | Refused. The limits themselves are accepted | High |
| VAL-02 | Send 0 and a negative number for a price or quantity | Refused if it makes no sense | High |
| VAL-03 | Send a very long text | A clear error, no cut data | Medium |
| VAL-04 | Send an impossible date, such as February 30 | Refused, not changed to another date | Medium |
| VAL-05 | Send an end date before the start date | 4xx with a clear message | High |
| VAL-06 | Send emoji, accents and right-to-left text | Saved and returned correctly, or refused clearly | Medium |

### Login and permissions

| ID | Check | What to look for | Priority |
|---|---|---|---|
| AUTH-01 | Send no token | 401 | High |
| AUTH-02 | Send an expired or wrong token | 401, no private details in the message | High |
| AUTH-03 | Use user A's token to read user B's data | 403 or 404, and no data of user B | High |
| AUTH-04 | Use user A's token to change or delete user B's data | 403 or 404, and nothing changed | High |
| AUTH-05 | Call an admin endpoint as a normal user | 403 | High |

### Format and method

| ID | Check | What to look for | Priority |
|---|---|---|---|
| FMT-01 | Send broken JSON | 400, never 500 | High |
| FMT-02 | Send the wrong Content-Type | 415 or 400, as documented | Medium |
| FMT-03 | Use a method that is not supported | 405, or as documented | Medium |
| FMT-04 | Ask for an ID that does not exist | 404 | High |
| FMT-05 | Send an ID in the wrong format | 400 or 404, never 500 | Medium |

### State and repeated requests

| ID | Check | What to look for | Priority |
|---|---|---|---|
| STATE-01 | Send the same create request twice | One record if the API promises it, or a clear conflict | High |
| STATE-02 | Delete the same record twice | The second answer is as documented, never 500 | Medium |
| STATE-03 | Change a record that is already closed or cancelled | Refused, the status does not change | High |
| STATE-04 | Two users book the last place at the same time | Only one booking is created | High |
| STATE-05 | Send too many requests, only if you have permission | 429 or another documented limit | Low |

### Error quality

| ID | Check | What to look for | Priority |
|---|---|---|---|
| ERR-01 | Read every error message | It says what to fix and has no stack trace, SQL or server path | High |
| ERR-02 | Compare error responses | The same structure on every endpoint | Medium |
| ERR-03 | Check the data after every refused request | Nothing was created or changed | High |

---

## Status codes

| Code | Meaning in negative tests |
|---|---|
| 400 or 422 | The data is wrong |
| 401 | Not logged in, or the token is not valid |
| 403 | Logged in, but not allowed |
| 404 | It does not exist, or the API does not want to show that it exists |
| 409 | Conflict with the current state |
| 500 | The server failed. In a negative test this is almost always a bug |

APIs are different. **The documentation of your API is the expected result.** If it says nothing, ask before you report a bug.

## A small Postman check

Add this to the **Tests** (Scripts > Post-response) tab of a negative request:

```javascript
pm.test("Refused with a 4xx status", () => {
  pm.expect(pm.response.code).to.be.within(400, 499);
});

pm.test("The error does not show server details", () => {
  pm.expect(pm.response.text()).to.not.match(/stack trace|SQLSTATE|Exception in/i);
});
```

## Example · Demo Booking App

Endpoint: `POST /bookings`

| ID | Request | Expected | Actual | Result |
|---|---|---|---|---|
| VAL-05 | End time before start time | 400 and a message about the time | 500 Internal Server Error | Fail |
| AUTH-03 | Customer A reads a booking of customer B | 403 or 404 | 404 | Pass |
| STATE-04 | Two customers book the same slot at the same time | One 201 and one 409 | Two 201 | Fail |

**Lesson:** VAL-05 looks small, but a 500 means that nobody planned for this case. STATE-04 is a double booking.

---

## Common mistakes

- Checking only the status code and not the saved data.
- Sending several wrong values in one request. You will not know which one was refused.
- Accepting a 500, because "the request was wrong anyway".
- Reporting 404 instead of 403 as a bug without reading the documentation.
