# Client Portal Registration

> **Status:** Feature-complete. All four registration channels
> (self-service phone-number, self-service email, staff-assisted, and
> kiosk — options 1–4 below), **login, password reset, and the post-login
> landing page are all built and verified** — see GitHub issues
> [#22367](https://github.com/hmislk/hmis/issues/22367) /
> [#22363](https://github.com/hmislk/hmis/issues/22363) /
> [#22370](https://github.com/hmislk/hmis/issues/22370) /
> [#22368](https://github.com/hmislk/hmis/issues/22368) /
> [#22369](https://github.com/hmislk/hmis/issues/22369) /
> [#22371](https://github.com/hmislk/hmis/issues/22371) and pull requests
> [#22372](https://github.com/hmislk/hmis/pull/22372) /
> [#22392](https://github.com/hmislk/hmis/pull/22392) /
> [#22400](https://github.com/hmislk/hmis/pull/22400) /
> [#22406](https://github.com/hmislk/hmis/pull/22406) /
> [#22413](https://github.com/hmislk/hmis/pull/22413) /
> [#22424](https://github.com/hmislk/hmis/pull/22424) — the last of these,
> PR #22424, is open and pending merge as of this update; the rest will
> appear once your deployment picks up `development`. Password reset by
> email is intentionally **not** included yet, even though accounts can
> now have a verified email — see
> [Login and Password Reset](#login-and-password-reset) below. Tracked
> under master issue [#22359](https://github.com/hmislk/hmis/issues/22359),
> original ask [#398](https://github.com/hmislk/hmis/issues/398).

## Overview

The **Client Portal** lets a patient create their own login account for the
HMIS web portal, instead of every portal account having to be set up by
hospital staff one at a time. Once registered, a patient logs in with their
phone number or email plus a password — the same way hospital staff log in
today, but as a separate, patient-only account type that has none of the
staff menus or permissions.

Registration is designed around one rule: **a portal account always
attaches to a person who is already known to the hospital, or becomes known
to the hospital at the moment of registration.** There is no "create an
account for a stranger with no visit history" path — every account traces
back to a specific patient record.

## The Four Ways to Register

### 1. Ask hospital staff to set it up for you — **available now**

If you're at the hospital or on the phone with a staff member, they can
create your portal account for you directly from their own staff login —
no OTP needed, because the staff member verifies who you are in person or
by phone. Tracked in
[#22363](https://github.com/hmislk/hmis/issues/22363), pull request
[#22392](https://github.com/hmislk/hmis/pull/22392).

**For staff:** this is an internal admin screen, reached via
**Administration → Create Client Portal Account** (requires the
`ClientPortalCreateAccount` privilege — see
[For Administrators](#for-administrators) below). Search for the patient by
phone number, PHN, or name, select them from the results, then set a
password on their behalf:

| Step 1 — search and select | Step 2 — set password |
|---|---|
| ![Search results](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_22363_search_results.png) | ![Password form](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_22363_password_form.png) |

| Step 3 — confirmation |
|---|
| ![Success](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_22363_success.png) |

Unlike the phone-OTP path, there's no multi-match picker here — searching
directly and picking a row from the results **is** the disambiguation
step, so a shared household phone number isn't a special case for this
channel. If the selected person already has an active portal account, the
screen blocks creating a second one and points staff to login/password
reset instead:

![Account already exists](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_22363_duplicate_blocked.png)

### 2. Register yourself using your phone number — **available now**

If your phone number is already on file at the hospital (from a previous
visit), you can register from home at **`/client_portal/register_phone.xhtml`**:

1. Enter your phone number.
2. The hospital sends you a one-time code (OTP) by SMS.
3. Enter the code to verify it's really your phone.
4. Set a password for your new account.

| Step 1 — enter phone number | Step 2 — enter OTP |
|---|---|
| ![Phone entry step](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_phone_registration_step1_phone.png) | ![OTP entry step](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_phone_registration_step2_otp.png) |

> The "OTP SMS failed to send" banner in the screenshot above is a
> **local/dev-only artifact** — it appears when no SMS gateway is
> configured for the environment. On a properly configured deployment the
> OTP is delivered by SMS and this message doesn't appear. See
> [Troubleshooting](#troubleshooting-for-support-staff) below.

If your phone number isn't on file yet, this path won't find you:

![No matching patient record](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_22367_no_match_rejected.png)

— see the **Kiosk** option below (once built), or ask staff (option 1,
once built).

If you already have a portal account for that person, trying to register
again shows a message telling you an account already exists instead of
creating a duplicate:

![Account already exists](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_22367_duplicate_blocked.png)

### 3. Register yourself using your email address — **available now**

Same idea as the phone method (option 2), but with an email instead: your
email must already be on file, you'll receive a one-time code by email
instead of SMS, and you verify it the same way before setting a password.
Register from home at **`/client_portal/register_email.xhtml`**:

1. Enter your email address.
2. The hospital sends you a one-time code (OTP) by email.
3. Enter the code to verify it's really your email.
4. Set a password for your new account.

| Step 1 — enter email address | Step 2 — enter OTP |
|---|---|
| ![Email entry step](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client-portal-email-registration-step1-email.png) | ![OTP entry step](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client-portal-email-registration-step2-verify.png) |

> The "OTP email failed to send" banner in the screenshot above is a
> **local/dev-only artifact** — it appears when no email gateway is
> configured for the environment. On a properly configured deployment the
> OTP is delivered by email and this message doesn't appear. See
> [Troubleshooting](#troubleshooting-for-support-staff) below.

If your email address isn't on file yet, this path won't find you — same
"No Matching Patient Record" message as the phone channel:

![No matching patient record](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client-portal-email-registration-no-match.png)

If you already have a portal account for that person (registered via any
channel — phone, staff-assisted, or a previous email registration), trying
to register again by email shows the same "account already exists" message
rather than creating a duplicate, and — importantly — never discloses the
account holder's name before this point:

![Account already exists](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client-portal-email-registration-duplicate-blocked.png)

Once complete:

![Registration complete](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client-portal-email-registration-step3-complete.png)

Built, verified, and merged — [#22368](https://github.com/hmislk/hmis/issues/22368), PR [#22406](https://github.com/hmislk/hmis/pull/22406).

### 4. Register at a hospital kiosk — **available now**

Hospitals can set up a self-service registration terminal in the lobby or
reception area, restricted to that terminal's network so it can't be used
remotely, at **`/client_portal/register_kiosk.xhtml`**. The kiosk still
verifies you by OTP, but — unlike registering from home (options 2 and
3) — the phone or email you enter doesn't have to already be on file. If
it isn't, the kiosk creates your patient record on the spot as part of
registering your account. This is the only registration path that can
sign up someone with no prior hospital visit at all.

1. Choose phone or email as your verification method.
2. Enter your phone number or email address.
3. The hospital sends you a one-time code (OTP) by SMS or email.
4. Enter the code to verify it.
5. If it matches an existing patient record, you're taken straight to the
   password step (or a picker, if more than one record matches — see
   [What If My Family Shares One Phone Number?](#what-if-my-family-shares-one-phone-number)
   below). If it matches **no** existing record, fill in your name,
   title, gender, and date of birth to create your patient record on the
   spot.
6. Set a password for your new account.

| Existing patient — registration complete | New patient — falls through to password step |
|---|---|
| ![Phone registration complete](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_22369_kiosk_phone_success.png) | ![New patient falls through to password step](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_22369_kiosk_new_patient_password_step.png) |

Like the phone/email self-service channels, if the matched person already
has an active portal account, the kiosk blocks creating a duplicate:

![Account already exists](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_22369_kiosk_duplicate_blocked.png)

The kiosk terminal itself needs to be authorized via the
`Client Portal - Kiosk Allowed IPs` configuration key — see
[For Administrators](#for-administrators) below. An unauthorized terminal
(wrong IP, or the key left unconfigured) sees a "Terminal Not Authorized"
message and none of the registration flow — same fail-closed behavior as
an empty allowlist.

Built, verified, and merged — [#22369](https://github.com/hmislk/hmis/issues/22369), PR [#22413](https://github.com/hmislk/hmis/pull/22413).

## What If My Family Shares One Phone Number?

Many households — especially those with elderly parents or young children
— share a single phone number. The phone-registration path (option 2,
available now) accounts for this: when you verify a shared phone number by
OTP, if more than one patient record is linked to that number, you'll be
shown a list of the people registered under it and asked to pick who you
are before continuing. The one-time code verifies *the phone*, not *the
person* — picking yourself from the list is a separate step afterward.

## After You Register

You set a password during registration. Future sign-ins use your phone or
email plus that password — the one-time code is only needed at
registration, and again if you ever need to reset a forgotten password.

Signing in takes you to a landing page showing your hospital's name,
address, and contact details, along with a personalized welcome message:

![Client Portal landing page](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/22371-landing-page-logged-in.png)

Features like viewing your bills, appointments, or lab reports are **not**
part of this first version — the landing page clearly labels these as
"coming soon" placeholders; they'll be added in later updates. If you
navigate to the landing page without being logged in, you'll see a short
message directing you back to the login page instead:

![Not logged in](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/22371-landing-page-logged-out.png)

## Login and Password Reset

Once you have a Client Portal account (via any registration channel above),
sign in at **`/client_portal/login.xhtml`** with your phone number or email
plus the password you set at registration:

| Login form | After logging in |
|---|---|
| ![Login form](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_22370_login_form.png) | ![Logged in](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/22371-landing-page-logged-in.png) |

Logging in takes you to the [landing page](#after-you-register) — your
institution's details, a personalized welcome, and a **Log Out** button.

If your phone number is shared with other family members who also have
accounts, or you simply forget your password, use **Forgot your
password?** on the login page (or go directly to
**`/client_portal/reset_password.xhtml`**):

1. Enter the phone number or email on your account.
2. If more than one account matches (shared household phone), pick which
   one is yours — same picker pattern as the registration flow.
3. The hospital sends a one-time code (OTP) to that phone number.
4. Enter the code, then set a new password.

| Enter phone/email | Verify OTP | Reset complete |
|---|---|---|
| ![Reset form](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_22370_reset_form.png) | ![Reset OTP step](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_22370_reset_otp.png) | ![Reset complete](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/client_portal_22370_reset_complete.png) |

> **Password reset by email is not available yet.** If your account's
> contact on file is a phone number, reset works as described above. If it
> matches only by email (not currently possible until the email-OTP
> registration channel, [#22368](https://github.com/hmislk/hmis/issues/22368),
> ships), you'll see a message explaining email reset isn't available yet
> and to try your phone number, or contact support.

## For Administrators

### Setting the default institution (for the landing page and kiosk PHN generation)

The Client Portal landing page and the kiosk's new-patient PHN generation
both need a way to resolve "which institution is this deployment for"
without a logged-in staff session. Flag the institution to use via
**Administration → Manage → Institutions → (Edit an institution) →
Default Institution** checkbox:

![Default Institution checkbox](https://raw.githubusercontent.com/wiki/hmislk/hmis/images/22371-admin-default-institution-checkbox.png)

Only one institution can be flagged at a time — checking the box on one
institution automatically un-checks it on any other institution that was
previously flagged. If no institution is ever flagged (the common case for
a single-institution deployment), the system falls back to the
lowest-ID institution automatically, so most deployments don't need to
touch this setting at all.

### Granting staff access to the staff-assisted channel

Staff who should be able to create Client Portal accounts on a patient's
behalf need the **`ClientPortalCreateAccount`** ("Create Client Portal
Account") privilege, assigned the normal way: **Administration → Manage
Users → (select the user) → Manage Privileges → List Privileges**, check it
under the **Administration** section of the privilege tree, then **Update
User Privileges**. As with any privilege change, the affected staff member
needs to log out and back in for it to take effect (privileges are cached
per session at login).

### Configuration keys

The phone-registration channel reads these configuration keys (via the
usual application configuration screen), all optional with sensible
defaults:

| Key | Default | Purpose |
|---|---|---|
| `Client Portal - OTP Length` | 6 | Digits in the generated OTP. Values below 4 or above 12 fall back to the default. |
| `Client Portal - OTP Timeout Minutes` | 2 | How long an OTP stays valid after it's sent. |
| `Client Portal - Custom SMS Body Message for Send OTP` | *(built-in message)* | Optional custom SMS template for registration OTPs. Use `{otp}` as a placeholder for the code. |
| `Client Portal - Custom SMS Body Message for Password Reset OTP` | *(built-in message)* | Same idea, for password-reset OTPs — kept as a separate key so the two messages can be worded differently (e.g. "registration code" vs "password reset code"). |
| `Client Portal - Custom Email Subject for Send OTP` | `Your Client Portal Registration Code` | Subject line for registration OTP emails. |
| `Client Portal - Custom Email Body Message for Send OTP` | *(built-in message)* | Optional custom email body template for registration OTPs. Use `{otp}` as a placeholder for the code, same convention as the SMS template key. |
| `Client Portal - Theme Color` | `#1b4332` (forest green) | Accent color for the registration page. |
| `Client Portal - Logo URL` | *(none — shows a generic icon)* | Optional hospital logo shown on the registration page. |
| `Client Portal - Kiosk Allowed IPs` | *(empty — fails closed)* | Comma-separated list of IP addresses allowed to use the kiosk registration terminal (`/client_portal/register_kiosk.xhtml`). Checked the same way `WebUser.isIpAllowed()` checks its per-staff-user allowlist. **Must be set** for any kiosk terminal to work — an empty value blocks all access, matching, unauthorized-terminal behavior rather than accidentally allowing all IPs. |

OTP delivery uses the same SMS/email gateway configuration as the rest of
the system (channel-booking OTPs, reminders, etc.) — there's nothing
registration-specific to configure for the gateways themselves.

## Troubleshooting (for support staff)

- **"OTP SMS failed to send" / "OTP email failed to send" appears for
  every registration attempt** — the environment's SMS or email gateway
  isn't configured or is failing. Check the usual gateway configuration
  keys. The registration flow still lets the patient proceed to the
  OTP-entry screen even when delivery fails (so the flow is testable
  without a gateway), so this message alone doesn't block testing — but it
  does mean **no real patient can complete registration** until the
  gateway is fixed.
- **"No Matching Patient Record"** — the phone number or email address the
  patient entered doesn't match any active `Patient` record's contact
  details on file. Ask the patient to confirm the exact number/address
  registered with the hospital, or direct them to update their contact
  details in person. The phone/email self-service channels deliberately do
  not create new patient records — direct the patient to a kiosk terminal
  instead, which can create one on the spot.
- **"Terminal Not Authorized" at the kiosk** — the terminal's IP address
  isn't in the `Client Portal - Kiosk Allowed IPs` configuration key (or
  the key is empty/unconfigured, which fails closed by design). Confirm
  the terminal's actual outbound IP (check for NAT/proxying between the
  terminal and the app server — the app checks `X-Forwarded-For` first,
  falling back to the raw connection address) and add it to the allowlist.
- **"Account Already Exists"** — the selected person already has an active
  portal account. Direct them to log in, or use **Forgot your password?**
  if they don't remember their password.
- **A shared household phone number shows the wrong person, or too many
  people** — this reflects whichever `Patient` records in the system have
  that phone number on file; it's not a bug in the picker itself. Data
  cleanup (correcting phone numbers on stale/duplicate patient records) is
  the usual fix.
- **"Incorrect phone/email or password"** at login — deliberately generic
  (doesn't reveal whether the phone/email matched an account at all, to
  avoid account enumeration). If the patient is sure of their phone/email,
  direct them to password reset.
- **"Email Reset Not Yet Available"** at password reset — expected until
  the email-OTP registration channel (#22368) ships and accounts can have a
  verified email on file. Direct the patient to reset via phone number
  instead, or contact support if they only have an email on file.
- **"No Matching Account"** at password reset — no active `ClientAccount`
  matches that phone/email at all (different from "Account Already Exists"
  during registration, which means an account *does* exist). Direct them to
  register instead.

## For Developers

This feature is being built in phases, each with its own GitHub issue and
pull request under master issue
[#22359](https://github.com/hmislk/hmis/issues/22359):

| Phase | Issue | Status |
|---|---|---|
| Foundation (entity, facade, enums, pure utilities) | [#398](https://github.com/hmislk/hmis/issues/398) | Merged — PR [#22358](https://github.com/hmislk/hmis/pull/22358) |
| Self-service phone-OTP registration | [#22367](https://github.com/hmislk/hmis/issues/22367) | Merged — PR [#22372](https://github.com/hmislk/hmis/pull/22372) |
| Staff-assisted registration | [#22363](https://github.com/hmislk/hmis/issues/22363) | Built, verified — PR [#22392](https://github.com/hmislk/hmis/pull/22392) open |
| Login and password reset | [#22370](https://github.com/hmislk/hmis/issues/22370) | Merged — PR [#22400](https://github.com/hmislk/hmis/pull/22400) |
| Self-service email-OTP registration | [#22368](https://github.com/hmislk/hmis/issues/22368) | Merged — PR [#22406](https://github.com/hmislk/hmis/pull/22406) |
| Kiosk registration | [#22369](https://github.com/hmislk/hmis/issues/22369) | Merged — PR [#22413](https://github.com/hmislk/hmis/pull/22413) |
| Landing page, default institution, deferred DDL regen | [#22371](https://github.com/hmislk/hmis/issues/22371) | Built, verified — PR [#22424](https://github.com/hmislk/hmis/pull/22424) open |

Key implementation pieces from the phone-OTP channel, reusable by the
remaining channels:

- `ClientAccount` entity (`com.divudi.core.entity.ClientAccount`) — `@ManyToOne` to `Person`, intentionally not `@OneToOne` (a retired account and a new active one can coexist).
- `ClientAccountFacade.createIfNoActiveAccount(personId, newAccount)` — locks the `Person` row (`PESSIMISTIC_WRITE`) for the duration of the check-then-create, preventing two concurrent registrations for the same person from both succeeding. First implementation of this locking pattern; later channels should reuse it rather than re-implementing.
- `ClientPortalMatcher.classify(List<Patient>)` — pure 0/1/many match classifier (`com.divudi.core.util`).
- `ClientPortalOtpGenerator.generate(int length)` — pure OTP code generator.
- `ClientPortalPhoneRegistrationController` (`com.divudi.bean.clientportal`, `@ViewScoped`) — the OTP send/verify/match/register controller for this channel; a template for the email-OTP and kiosk controllers.
- `client_portal/register_phone.xhtml` — standalone public page (no internal template), matching the pre-existing `patient_portal/portal_login.xhtml` structural/CSS pattern.
- `MessageType.ClientPortalRegistrationOTP` — distinct from the pre-existing `MessageType.PatientPortalOTP` used by channel-booking payments.

Staff-assisted channel (#22363) additions, reusable by remaining channels:

- `ClientPortalStaffRegistrationController` (`com.divudi.bean.clientportal`, `@ViewScoped`) — no OTP step; multi-criteria `Patient` search (phone/PHN/name) built as a small dedicated JPQL query rather than reusing the large pre-existing `PatientController` (OPD-billing-flow-specific, not a good fit here).
- `admin/client_portal/staff_assisted_registration.xhtml` — template for any *internal, staff-facing* Client Portal admin screen: uses the normal app template (`ui:composition template="/resources/template/template.xhtml"`), unlike the standalone public pages (`client_portal/register_phone.xhtml`, `patient_portal/portal_login.xhtml`).
- New privilege `Privileges.ClientPortalCreateAccount`, registered as a sibling under the existing `adminNode` in `UserPrivilageController.createPrivilegeHolderTreeNodes()` — the pattern to follow for any further admin-only Client Portal screens.

Login and password reset (#22370) additions, reusable by remaining channels:

- `ClientPortalSessionController` (`com.divudi.bean.clientportal`, `@SessionScoped`) — holds the logged-in `ClientAccount`, entirely separate from the staff `SessionController`. First session-scoped bean in this package; any future client-facing page that needs to know "who's logged in" should inject this rather than creating a parallel mechanism.
- `ClientAccountFacade.findByVerifiedPhoneOrEmail(String)` — returns all active accounts matching a phone or email exactly (can be more than one for a shared household phone). Login disambiguates by checking `SecurityController.matchPassword(...)` against each candidate rather than showing a picker, since only the real account holder knows their own password; password reset shows a picker (same pattern as registration) since there's no password yet to disambiguate by at that point.
- `MessageType.ClientPortalPasswordResetOTP` — distinct from `ClientPortalRegistrationOTP` so a phone's registration-OTP and password-reset-OTP `Sms` rows never cross-match.
- `ClientPortalLoginController` / `ClientPortalPasswordResetController` (`com.divudi.bean.clientportal`, `@ViewScoped`) — templates for any future auth-adjacent Client Portal controller.
- `client_portal/login.xhtml` / `client_portal/reset_password.xhtml` — standalone public pages, same pattern as `register_phone.xhtml`.
- **Known gap, by design, not a bug:** password reset only supports phone/SMS OTP for now. Accounts can now have a verified email (email-OTP registration, #22368, has shipped), but wiring that into the reset flow itself is a separate follow-up, not built as part of #22368 — building it would have expanded that issue's scope beyond "add the email registration channel." If an account is matched only by email, the reset flow shows an explicit "not available yet" message rather than silently failing.

Self-service email-OTP registration (#22368) additions, reusable by the remaining (kiosk) channel:

- `AppEmail.otp` (`com.divudi.core.entity.AppEmail`) — new nullable `String` field, added to mirror `Sms.otp`. `AppEmail` already existed for general email logging (see `EmailController`, `InwardDocumentUploadController`) but had no field for storing a one-time code before this.
- `MessageType.ClientPortalEmailRegistrationOTP` — distinct from `ClientPortalRegistrationOTP` (phone) so a person's phone-OTP and email-OTP traffic never cross-match, same reasoning as why registration and password-reset already have separate values.
- `ClientPortalEmailRegistrationController` (`com.divudi.bean.clientportal`, `@ViewScoped`) — a structural mirror of `ClientPortalPhoneRegistrationController`, injecting `EmailFacade` (pre-existing, previously used only via ad hoc inline JPQL from other controllers — no custom finder methods added, following the same "thin facade, JPQL in the controller" pattern as `SmsFacade`) and `EmailManagerEjb.sendEmail(List<String>, String, String, boolean)` (the non-deprecated overload) instead of `SmsFacade`/`SmsManagerEjb`. Matches by `Person.email` instead of `Patient.patientPhoneNumber`.
- `client_portal/register_email.xhtml` — structural/CSS copy of `register_phone.xhtml`, same standalone-page pattern, same OTP-digit-box JS widget reused unmodified.
- The `AppEmail.otp` column followed the same deferred-DDL convention as the `CLIENTACCOUNT` table (see below) — folded into #22371's one-time regen, now done.

Kiosk registration (#22369) additions:

- `ClientPortalKioskRegistrationController` (`com.divudi.bean.clientportal`, `@ViewScoped`) — merges the phone/email OTP template pattern with a `ContactType` (`PHONE`/`EMAIL`) toggle and a new-patient-creation branch. Reuses `ClientPortalIpAllowlist`, `ClientAccountCreationChannel.KIOSK`, `ClientPortalMatcher`, `ClientPortalOtpGenerator`, and `ClientAccountFacade.createIfNoActiveAccount` from the foundation PR — no new foundation pieces needed, everything the design spec called for (`ClientPortalIpAllowlist`, `ClientAccountCreationChannel.KIOSK`) was already added ahead of time in #22358.
- **New-patient creation is the one genuinely new code path** in this channel: mirrors `PatientController.saveSelected()`'s save sequence (Person `create` → Patient `createAndFlush` → PHN generation via `applicationController.createNewPersonalHealthNumber(...)`) but skips the staff-oriented mandatory-field checks (title/gender/dob/area gates behind `configOptionApplicationController`) since the kiosk is a public, unauthenticated terminal — not a staff data-entry screen. Sets `PatientRegistrationSource.KIOSK` explicitly (a field that already existed for this exact purpose, from issue #21181, otherwise defaults to `WALK_IN` on persist). No `creater`/`createdInstitution` set, matching the phone/email self-service channels' anonymity.
- `ClientPortalIpAllowlist.isAllowed(requestIp, allowedIpsCsv)` (from #22358) is called with the request IP resolved the same way `SessionController.populateRequestInfo()` resolves it for audit logging (`X-Forwarded-For` header, falling back to `HttpServletRequest.getRemoteAddr()`) — there was no existing shared public helper for this outside `SessionController`, so the kiosk controller resolves it independently rather than depending on a session-scoped bean's private method.
- Single-use OTP consumption (`sms.setOtp(null)` / `email.setOtp(null)` after successful verify) applied to **both** phone and email from the start in this controller — the email self-service channel (#22406) got this via a CodeRabbit review finding after the fact, but phone self-service (#22367) and password reset (#22370) still don't have it (tracked in the still-open follow-up #22403). Doing it here from the start avoids repeating that same review cycle for a third controller.
- `client_portal/register_kiosk.xhtml` — structural/CSS copy of `register_email.xhtml` (same OTP digit-box JS widget, countdown timer, step indicators, forest-green theme), plus: a hard IP-gate panel that renders before anything else and blocks the entire rest of the flow when `ipAllowed` is false; a phone/email contact-type toggle (two `p:commandButton`s with `actionListener="#{...switchContactType('PHONE'/'EMAIL')}"` — no existing `p:selectOneButton`-bound-to-enum precedent was found elsewhere in the codebase, so this simpler pattern was used instead); and a new-patient form (title/name/gender/dob) whose title→sex auto-derivation AJAX wiring (`p:ajax event="change" listener="#{...updateSexByTitle}"`) was copied from the pre-existing, unrelated `kiosk/kiosk_registration.xhtml` (issue #21198 — a different front-desk self-registration feature with no OTP/IP-restriction/`ClientAccount` involvement; do not confuse the two "kiosk" features).
- **Important distinction from a pre-existing, unrelated feature:** `com.divudi.bean.kiosk.KioskController` / `kiosk/kiosk_registration.xhtml` (issue #21198) is a **different** front-desk patient self-registration kiosk with no OTP, no IP restriction, and no `ClientAccount` involvement — it only creates `Patient`/`Person` records tagged with `PatientRegistrationSource.KIOSK` (a *different* enum from `ClientAccountCreationChannel.KIOSK` used here). The two features share the word "kiosk" and the `PatientRegistrationSource.KIOSK` enum value, but are otherwise unrelated; #22369's kiosk lives entirely under `client_portal/` and `com.divudi.bean.clientportal`.

Landing page, default institution, DDL regen (#22371) additions:

- `Institution.defaultInstitution` (`com.divudi.core.entity.Institution`) — new `boolean` field, same `default<Noun>` naming idiom as the pre-existing (otherwise-unused) `WebLanguage.defaultLanguage`. `InstitutionFacade.findDefaultInstitution()` returns the flagged institution if one exists (`retired=false`), else falls back to the lowest-ID active institution — pure JPQL, no native SQL. `InstitutionFacade.clearDefaultInstitutionExceptFor(id)` enforces single-flag exclusivity, called from `InstitutionController.saveSelectedInstitution()` whenever the saved institution is flagged as default.
- `ClientPortalHomeController` (`com.divudi.bean.clientportal`, `@ViewScoped`) — new controller backing `client_portal/home.xhtml`. Lazily resolves and caches `institutionFacade.findDefaultInstitution()` per view, and exposes `logout()` (delegates to `ClientPortalSessionController.logout()`, then navigates back to login via `faces-redirect`).
- `client_portal/home.xhtml` — new standalone page, same "Forest Health Aesthetic" structural/CSS pattern as `login.xhtml` (own `<style>`, no shared template), simplified to a single centered column. Guards logged-in vs. logged-out content with `h:panelGroup rendered="#{clientPortalSessionController.isLoggedIn()}"` (and its negation) rather than any `f:viewAction`-based redirect-on-load, avoiding the "never use `f:viewAction` on a session-scoped bean" pitfall entirely (this controller doesn't need `f:viewAction` at all).
- `ClientPortalLoginController.login()` changed from a `void` method to a `String`-returning navigation method — returns `null` on validation failure (stays on the login page, same as before) or `"/client_portal/home?faces-redirect=true"` on success. The `login.xhtml` button changed from `update="globalMessages portalContentPanel"` (ajax-only) to `ajax="false"` to let the navigation actually redirect, matching the `ajax="false"` convention already used for every other real-navigation button in this codebase (e.g. `institutions.xhtml`, `resources/ezcomp/menu.xhtml`'s `p:menuitem`s).
- **Kiosk NULL-PHN fix**: `ClientPortalKioskRegistrationController.saveNewPatient()` previously called `applicationController.createNewPersonalHealthNumber(sessionController.getInstitution())` — `sessionController.getInstitution()` (the staff-oriented `SessionController`) always returns `null` for the kiosk's anonymous, unauthenticated sessions, and `createNewPersonalHealthNumber` returns `null` immediately on a `null` institution before even checking the configured PHN strategy. Now calls `institutionFacade.findDefaultInstitution()` directly instead (the kiosk never has a staff session to fall back to, so this isn't a fallback chain — it's a direct fix). Verified: a kiosk-created patient's `PHN` is non-null when a Point-of-Issue number is configured (globally or on the resolved institution) — same PHN-generation prerequisites as every other registration path in the system, not something new introduced by this fix.
- Deferred DDL regeneration run via the `generate-ddl` skill, capturing `Institution.DEFAULTINSTITUTION`, `CLIENTACCOUNT` (from #22358), and `AppEmail.OTP` (from #22368) in one pass — see the [Database Schema DDL Generation Guide](https://github.com/hmislk/hmis/wiki/Database-Schema-DDL-Generation-Guide) for the latest `createDDL.sql`.

Design spec and plans:

- Design spec: [`docs/superpowers/specs/2026-07-23-client-portal-registration-design.md`](https://github.com/hmislk/hmis/blob/development/docs/superpowers/specs/2026-07-23-client-portal-registration-design.md)
- Foundation implementation plan: [`docs/superpowers/plans/2026-07-23-client-portal-registration-foundation.md`](https://github.com/hmislk/hmis/blob/development/docs/superpowers/plans/2026-07-23-client-portal-registration-foundation.md)
- Handover notes for the next phase: [`docs/superpowers/handover/2026-07-24-client-portal-registration-handover.md`](https://github.com/hmislk/hmis/blob/development/docs/superpowers/handover/2026-07-24-client-portal-registration-handover.md)

**Resolved by #22371** (previously tracked here as known gaps): the
`CLIENTACCOUNT` table and `APPEMAIL.OTP` column DDL regeneration has now
run (see above); the kiosk's `NULL` PHN bug is fixed — new patients now
get a real PHN whenever a Point-of-Issue number is configured, the same
prerequisite every other registration path already had.

**Still-open, deliberate gap** (not a bug): OTP attempt-limiting/cooldown/
atomic-consumption hardening was flagged in code review and deliberately
deferred rather than scope-creeping the phone-OTP PR — see the discussion
on PR #22372 for the reasoning, and #22403 for the tracking issue (kiosk
got single-use OTP consumption from the start, but not the throttling/
session-fixation pieces #22403 covers).

## Related Articles

- [User Access and Security Management](https://github.com/hmislk/hmis/wiki/User-Access-and-Security-Management)
- [Road-map](https://github.com/hmislk/hmis/wiki/Road-map)
