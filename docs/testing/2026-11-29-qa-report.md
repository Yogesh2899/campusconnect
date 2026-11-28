# CampusConnect Test Execution Report

**Run date:** 29 November 2026 (IST)  
**Testing responsibility:** Yogesh Goyal  
**Source revision:** [`ff05f94`](https://github.com/Yogesh2899/campusconnect/commit/ff05f94e6d30ff93ad6795b75c28e7daff9eec82)  
**Live application:** [Thapar Connect on Vercel](https://thapar-connect-vercel.vercel.app/)

## Evidence already in the repository

The source revision includes a [Node integration suite](../../code/tests/auth.test.mjs) and [instructions to run it](../../code/README.md#test-and-deploy). It also includes the EST test plan and test cases. No GitHub Actions test workflow or saved execution log was found on the audited `main` revision. A test file shows the intended coverage. The results below show what was executed for this review.

## Live browser smoke test

**Result:** 11 passed, 0 failed. Checked using the in-app Chromium browser without a signed-in account.

| ID | Check | Observed result | Status |
| --- | --- | --- | --- |
| LIVE-01 | Open the landing page | The main heading appeared after the intro. | Pass |
| LIVE-02 | Open How it works | The browser reached the section anchor and displayed the scheduling steps. | Pass |
| LIVE-03 | Switch the color theme | The switch entered dark mode and exposed the switch back to light mode. | Pass |
| LIVE-04 | Open registration from the landing page | The Create student account form loaded and displayed the Student ID field. | Pass |
| LIVE-05 | Search and select a department | Searching for Computer Science returned the CSE department and selection populated the field. | Pass |
| LIVE-06 | Submit a blank registration form | The browser focused a missing required field and stayed on registration. | Pass |
| LIVE-07 | Return to sign-in from registration | The Student login screen loaded. | Pass |
| LIVE-08 | Open email-code sign-in | The page displayed the institutional email input and send-code control. | Pass |
| LIVE-09 | Switch from student to faculty sign-in | Teacher login loaded and offered faculty activation. | Pass |
| LIVE-10 | Follow the admin access link | The Admin login page displayed its sign-in control. | Pass |
| LIVE-11 | Show and hide the registration password | The password field switched to plain text and returned to masked input. | Pass |

Live checks exercised public navigation and client-side behavior. Delivery of actual institutional-email codes and authenticated behavior on the Vercel deployment require dedicated test accounts.

## Local integration test

**Result:** 14 of 14 scenarios passed. The Node runner also counts the enclosing parent test.

The application ran from the source revision above in Next.js development mode with Node.js 24.18.0 and a disposable PostgreSQL 18.6 database on loopback. All seven recorded Prisma migrations applied. The run used synthetic accounts and a local test mail capture. A Windows symlink restriction required installing dependencies from `package.json` with npm, so some resolved dependency versions differed from the pnpm lockfile.

| ID | Scenario | Status |
| --- | --- | --- |
| INT-01 | Institutional enrollment and account role requirements | Pass |
| INT-02 | Expired verification codes and verification attempt limits | Pass |
| INT-03 | Verified registration and duplicate student ID handling | Pass |
| INT-04 | Student sign-in, role access and directory views and PDF | Pass |
| INT-05 | Passwordless sign-in and one-time email codes | Pass |
| INT-06 | Verification and sign-in email content in the local mail capture | Pass |
| INT-07 | Password reset and revocation of earlier sessions | Pass |
| INT-08 | Additional verification for administrator actions | Pass |
| INT-09 | Faculty invitation and activation | Pass |
| INT-10 | Calendar, duplicate booking checks, meeting decisions and account-specific actions | Pass |
| INT-11 | Admin provisioning, announcements, account safeguards and CSV | Pass |
| INT-12 | Account suspension, session revocation and sign-out | Pass |
| INT-13 | Directory-based faculty activation and sign-in | Pass |
| INT-14 | Administrator workspace switching and roster processing | Pass |

## Static verification and remaining coverage

| Check | Result | Notes |
| --- | --- | --- |
| Type checking | Pass | `npm run typecheck` completed route type generation and TypeScript checking. |
| Production build | Blocked locally | The Windows sandbox denied directory creation during the webpack build. The integration run used the development server. |
| Authenticated Vercel workflows | Pending | A dedicated student account and faculty account or staging access are needed to confirm production booking and decision flows. |
| Actual institutional-email delivery | Pending | The integration run validated generated email contents with the local mail capture. |
| Independent peer report | Pending | The EST peer report requires a separate reviewer’s observations. |

No production bookings, account changes or outbound test emails were created.
