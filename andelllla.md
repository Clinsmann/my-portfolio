# Andela Engineering Assessment Q&A

Based on four silent screen recordings and the supplied wireframe from December 4, 2026. The questions paraphrase the onscreen material, including the expected behavior shown in the prompts and tests.

## Assessment format and rules

**Q: What scenarios are in each assessment track?**

A: React Engineering covers debugging user creation (35 minutes), checking for compromised accounts via an API (50 minutes), and showing a password alert in React (45 minutes). Fullstack Node.js covers the same debugging exercise (35 minutes), rebuilding dashboard permissions in JavaScript (45 minutes), and showing the React alert (25 minutes).

**Q: How do the timers and partial credit work?**

A: The recordings show a 48-hour submission window with a separate timer for each scenario. The scenarios are independent, but each must be attempted before final submission. Partial work can earn credit.

**Q: What tools and references are allowed?**

A: The React Engineering scenarios and the first two Fullstack Node.js scenarios require the Qualified browser editor and prohibit AI. The Fullstack Node.js password-alert scenario encourages AI alongside the candidate’s own thinking and asks candidates to complete the exercise in Qualified. Cite outside references in the notes where the prompt allows them.

**Q: What preparation does the assessment screen offer?**

A: It links a prep guide and offers a practice simulation for learning the editor. The start screen requires a webcam for identification and asks that the candidate’s face stay visible throughout the assessment.

## Investigate the Bug

**Q: What user-creation problem was reported?**

A: Customers with social-media enrichment enabled reported an HTTP 500 error after clicking **Create**. The starter code fetches social profiles by email and then tries to save them in PostgreSQL. The footage does not establish a root cause.

**Q: What behavior did the supplied examples reproduce?**

A: Two sample accounts save successfully. Three others should also save, but the prompt says they currently return `false`.

**Q: What should the investigation handoff contain?**

A: In **Your Notes**, write a technical email to senior engineer Casey about the findings and a support-ticket comment on #9584 to help Tamara advise the customer. The prompt evaluates investigation and communication and can award full credit without a completed fix or passing sample tests.

## Checking for Compromised Accounts

**Q: When should AppCo check for breaches?**

A: After a successful login, the login logic should use Hack Check to look up breaches for the signed-in user. The supplied Web Preview already displays the last login result, so the exercise asks only for changes to the login logic.

**Q: Which breaches qualify for an alert?**

A: All three conditions must hold. `IsSensitive` is `false`, `DataClasses` contains `Passwords`, and `AddedDate` is later than the user’s `lastLogin`.

**Q: What should the login result contain when breaches qualify?**

A: Return `success: true` and set `meta.suggestPasswordChange` to `true`. Each entry in `meta.breachedAccounts` contains `name`, `domain`, `breachDate`, and `addedDate`.

**Q: What do the API responses for the two test users mean?**

A: The safe test user gets HTTP 404, which this exercise defines as no known breaches. The other test user gets HTTP 200 with breach records to filter.

## Rebuild Dashboard Permissions

**Q: Why does the dashboard need a fresh permission snapshot?**

A: The dashboard still showed refund access after Operations suspended that permission. Support managers need current access information before assigning requests.

**Q: What should `rebuildEffectivePermissions` return?**

A: It should return an object mapping each assigned user ID to the active permission names granted by their roles, using the supplied assignments, role-to-permission links, and permission records. The displayed tests expect inactive permissions and missing references or records to be ignored.

**Q: What does the sample permission test expect?**

A: The user with the admin and support roles gets `export_reports` and `view_accounts`. The support-only user gets `view_accounts`. Neither gets the inactive `issue_refunds` permission.

**Q: What should `userHasPermission` return?**

A: Return a boolean indicating whether the specified user currently has the named active permission. The task asks candidates to preserve both exported function interfaces and add tests.

## Change Password Alert

**Q: What should the dashboard show after sign-in?**

A: Add an **Alerts** card driven by `suggestPasswordChange` in the auth metadata. With no alert, the card is white and says “No alerts.” With an alert, the card is yellow, lists each breach’s added date and name from `breachedAccounts`, and recommends changing the AppCo password if it was reused on one of those sites.

**Q: What should the two alert buttons do?**

A: **Dismiss** clears `suggestPasswordChange` and restores the white “No alerts” card for the rest of the session. **Change password** appears in the warning, and its action is outside the exercise’s scope.

**Q: Does the alert exercise depend on implementing the breach API?**

A: The React exercise uses the supplied auth metadata. Its test users already provide zero breaches and three breaches, and the wireframe serves as a guide for the content and behavior.

## Submission status shown

**Q: What results are visible in the recordings?**

A: The React Engineering review shows all three scenarios as “Ready for Scoring.” The Fullstack Node.js review shows “Error on Run” for the permissions scenario and “Ready for Scoring” for the other two. The recordings end before a final grade or official solution appears.
