# ErrEmptySessionCode-1356

---

LLMS index: [llms.txt](/docs-preview/pr-preview/pr-1/llms.txt)

---

- **Component:** component / meshery-server
- **Code:** `meshery-server-1356` (`ErrEmptySessionCode-1356`)
- **Severity:** Alert

## Short description

No session found in the request

## Long description

Unable to find "token" cookie in the request.

## Probable cause

- User is not authenticated with the selected Provider.
- Browser might be restricting use of cookies.

## Suggested remediation

- Choose a Provider and login to establish an active session (receive a new token and cookie). Optionally, try using a private/incognito browser window.
- Verify that your browser settings allow cookies.

[View the complete error code reference](/docs-preview/pr-preview/pr-1/reference/error-codes/)
