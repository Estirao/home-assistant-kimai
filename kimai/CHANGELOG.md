# Changelog

## 2.79.0

Kimai **2.79.0** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.79.0`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.79.0).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

**Compatible with PHP 8.3 to 8.5**

#### Features

- Keep the context menu inside the viewport (#6453) - thanks glazperle
- Pre-select browser timezone in Wizard (#6451)
- Added TimesheetQuery Event for plugin devs (#6473)

#### Maintenance

- Upgrade Tomselect (#6452)
- Fix twig and pagerfanta deprecations (#6450) (#6456)
- Added support for testing plugins in `dev` and `CI` (#6466) (#6467)

#### Security

- Upgrade frontend + composer dependencies (#6458) (#6450)
- Upgrade `xmlseclibs` to v5 (#6471)
- Support SAML logout, new configuration options, pin login to browser (#6472)
- Hard-disable of self-registration (#6450) - thanks sumrise0828

You can read more about all security reports [here](https://www.kimai.org/documentation/bughunter.html#published-vulnerabilities) or grab this [RSS feed](https://www.kimai.org/security.xml) to get notified about new published advisories.

Involved in this release: glazperle and kevinpapst

## 2.78.0

Kimai **2.78.0** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.78.0`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.78.0).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

**Compatible with PHP 8.3 to 8.5**

The required minimum PHP version is now 8.3. Read more at https://www.php.net/supported-versions.php.  If you are still using an older version of PHP, be aware that it has reached the end of its life cycle (EOL) and does not receive security updates. Upgrade to PHP 8.5 directly to avoid future issues, as Kimai will require it soon.

#### Improvements

- Require PHP 8.3 minimum (#6435)
- Code comments to stop false-negative advisories (#6448)
- Replace `empty()` on arrays with `=== []` (#6425) - thanks TomasVotruba
- Support plural forms in strings with counter (#6445)
- Translations update from Hosted Weblate (#6414) (#6442)

#### Bugfixes

- Apply default value for `page` param (#6437)
- Fix remove filter link on paginated listings (#6434) - thanks ardazeybek-dev
- Fix placeholder handling for empty text in KimaiForm (#6416)
- Fix `saml_config` is not defined in 2FA screens (#6418)
- The 2FA screen does not need social authentication (#6418)

#### 🚨 Security

The API method `PATCH /api/users/{id}` does not allow to change the email address of your own account anymore, if you
authenticate with an API token. The field `email` is not available in that case: requests that contain it are rejected with `400`,
even if the email address is unchanged. Changing the email address of other users still works (permission `edit_other_profile`).

- Upgraded composer and frontend dependencies (#6418)
- TOTP caching to prevent replay attacks (#6420)
- Send emails on security related changes (#6419)
- Only include visible user preferences in invoice model (#6418)
- Users change their own timesheets in punch-clock mode with team timesheet form (#6444) - thanks parasyte-eu
- Require full-auth for UI delete routes (#6440) - thanks kumamanui
- Prevent API tokens from changing their own email (#6439) - thanks sahinedu180
- Check fully authentication in user profile edit (#6436) - thanks kumamanui
- Apply team permissions to user reports, monthly projects report and weekly hours (#6323) - thanks dragomir-am
- Save API tokens as fast SHA-256 hash (#6421) - thanks RealThanhNguyxn

You can read more about all security reports [here](https://www.kimai.org/documentation/bughunter.html#published-vulnerabilities) or grab this [RSS feed](https://www.kimai.org/security.xml) to get notified about new published advisories.

Involved in this release: ardazeybek-dev, dragomir-am, kevinpapst, RealThanhNguyxn, sahinedu180, kumamanui, marcus905, TomasVotruba, aspopovic, Daniel Nylander, justcontributor, Massimo Pissarello, max, Michał Stelmach, milotype , ssantos, suyeon kim, Watchman89 and Yonggen

## 2.77.0

Kimai **2.77.0** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.77.0`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.77.0).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

**Compatible with PHP 8.2 to 8.5**

- Upgrade tests to PHPUnit 11 (#6410) - thanks TomasVotruba
- Delete `remember_me` cookie on SAML logout (#6409) 
- Emails cannot be changed to an invalid value by SAML (#6409) 
- Translations update from Hosted Weblate (#6407)

#### 🚨 Security

- Use new Twig Sandbox (#6400)
- Prevent invalid matching of non-ascii character in SAML identifier (#6409) - thanks xpnt0
- Prevent SAML replay attacks (#6411) - thanks xpnt0
- Require `X-Requested-With: Kimai` header in API session context (#6406) - thanks manus-pi
- Require full auth for certain API endpoints (#6408) - thanks Wiese39

You can read more about all security reports [here](https://www.kimai.org/documentation/bughunter.html#published-vulnerabilities) or grab this [RSS feed](https://www.kimai.org/security.xml) to get notified about new published advisories.

## 2.76.0

Kimai **2.76.0** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.76.0`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.76.0).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

**Compatible with PHP 8.2 to 8.5**

- Internal API: Allow dynamic rendering of meta-field values via includes (#6396)
- Translations update from Hosted Weblate (#6403) (#6392)

#### 🚨 Security

- New release to build new Docker images with the latest PHP fixes.
- Make `user delete` permission role aware (#6396) - thanks stilwel
- Secure the internal field handling: leading `_` means internal, [see docs](https://www.kimai.org/documentation/meta-fields.html)  (#6396) - thanks ashwnn
- Composer: critical security updates in dependencies (#6396)

You can read more about all security reports [here](https://www.kimai.org/documentation/bughunter.html#published-vulnerabilities) or grab this [RSS feed](https://www.kimai.org/security.xml) to get notified about new published advisories.

Involved in this release: kevinpapst, ArkaKhorchidian, aspopovic and Watchman89

## 2.75.0

Kimai **2.75.0** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.75.0`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.75.0).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

**Compatible with PHP 8.2 to 8.5**

#### Features

- New HTML email layout (#6390)
- Improved email test command (templates + language) (#6390)
- Export `Projects by month, activity and user` via code (faster & less memory) (#6369)
- Added Excel export for Project `Monthly report` (#6369)
- Send security related emails (#6390)
  - Email address was changed - thanks xpnt0
  - API Token was added
  - API Token was deleted

#### Maintenance

- Unify labels in form filter and tables: Duration, Costs, Revenue (#6369)
- Update browsers title/tab upon page load (#6385) - thanks to 6801318d8d
- Support datatable title and top margin (#6369)
- Get rid of more macro deprecations (#6369)
- Translations update from Hosted Weblate (#6365)

#### Bugfixes

- API: Recent timesheets endpoint documented invalid default value (#6382)
- API: Rates endpoints accept requests without rate and store that as zero (#6381)
- API: Duplicating a project does not copy hidden activities (#6383) - thanks kukanggg89
- Unlock screen for SAML users prevented noth logout and fully re-authentication (#6369)
- Multiple datatable on one page with activated "mobile" profile failed to activate context menu (#6369)
- Export PDF renderer failed to revert locale to the one of the request (#6369)
- Prevent negative break duration (#6369) - thanks Dekku-researcher 

#### 🚨 Security

- Prevent Twig Sandbox escapes (#6369) - thanks mioso
- Escape Avatar URLs (#6369) - thanks xpnt0 
- Calendar sidebar exposed another team's project and activity (#6356) - thanks to WojciechCiemski joostgrunwald
- Do not search in internal meta-fields (#6369) - thanks xpnt0 

You can read more about all security reports [here](https://www.kimai.org/documentation/bughunter.html#published-vulnerabilities) or grab this [RSS feed](https://www.kimai.org/security.xml) to get notified about new published advisories.

Involved in this release: kevinpapst, aspopovic, flytothehighest, Gabriel, Massimo Pissarello, Mika, milotype, Vág Csaba and Watchman89, WojciechCiemski, joostgrunwald, 6801318d8d, kukanggg89, Dekku-researcher, mioso, xpnt0

## 2.74.0

Kimai **2.74.0** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.74.0`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.74.0).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

**Compatible with PHP 8.2 to 8.5**

#### Changes

- API pagination opt-in via parameter (#6363) - thanks jonas-mayer19
- Allow to load work-contract statistics for many users at once (#6361)
- Renamed activity/project/customer permission sections for clarity [see docs](https://www.kimai.org/documentation/permissions.html#permissions) (#6360)
- Hidden customers can now be pre-selected through filter (#6340)
- Make long page-action dropdowns scrollable (#6360)
- Fix autocomplete on login forms (#6360) ([#274](https://github.com/kevinpapst/TablerBundle/issues/274))

#### 🚨 Security

- Bump dependencies 
- Improve pre-selected item handling in toolbar forms (#6359) - thanks dragomir-am and joostgrunwald

You can read more about all security reports [here](https://www.kimai.org/documentation/bughunter.html#published-vulnerabilities) or grab this [RSS feed](https://www.kimai.org/security.xml) to get notified about new published advisories.

Involved in this release: kevinpapst and jonas-mayer19

## 2.73.0

Kimai **2.73.0** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.73.0`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.73.0).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

**Compatible with PHP 8.2 to 8.5**

#### Changes

- Remove financial year setting, fix broken yearly reports (#6344)
- Invoice: do not show footnote number if tax row was hidden (#6335)
- Throw exception if LDAP is activated but dependency not installed (#6332)
- Fix decimal duration rounding (#6254) - thanks shu-chen-dot-ca
- Bump `phpoffice/phpspreadsheet` to v5 (#6335)
- Translations update from Hosted Weblate (#6328)
- Prevent managing the profiles of higher privileged users (#6350) - thanks HusseinTahaSEC 

#### 🚨 Security

- Do not include user-entity fields in supervisor API subresource (#6347) - thanks kats1123 
- Prevent password login for SAML accounts (#6334) - thanks mrhackcz

You can read more about all security reports [here](https://www.kimai.org/documentation/bughunter.html#published-vulnerabilities) or grab this [RSS feed](https://www.kimai.org/security.xml) to get notified about new published advisories.

Involved in this release: kevinpapst, AlaxLima, flytothehighest, Massimo Pissarello, Peter Törnstrand and Webcapitalos Adminos

## 2.72.1

Kimai **2.72.1** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.72.1`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.72.1).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

A new release to trigger new Docker images, after the latest CVEs were patched and the base images updated.

## 2.72.0

Kimai **2.72.0** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.72.0`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.72.0).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

**Compatible with PHP 8.2 to 8.5**

#### Features & Maintenance

- Bump Docker to PHP 8.5, use custom ICU data to fix timezone issues in some countries (#6318)
- Search invoice history by invoice number (#6287) - thanks Deniiz23 
- Highlight unpaid invoices in listings
- Run the search on Enter instead of saving the filter as default (invoice & export screen) (#6291) - thanks dgesteves 
- Run `pnpm lint` during CI
- Updated translations (#6292) (#6306)
- Fix twig deprecations: missing default parameter in macros
- Improved invoice overdue calculation (internal API bug, no visible changes)
- Bumped frontend and composer packages

#### Bugfixes

- Keep the calendar month in the URL on reload (#6324) - thanks shu-chen-dot-ca 
- Use correct TTL settings for "password reset" links
- Reduce default TTL for "password reset" links to 0.5h
- Use consistent currency aware monetary rounding half-up, mainly for invoices (#6317)
- Memory safe export preview (#6295)
- Do not fail on unpersisted entities in rate calculation (mass import via internal API)

#### 🚨 Security

- Disable login route if SAML is active and user disabled form login (#6311) - thanks mrtxmrtx
- Validate custom-field values submitted via API (#6301) - thanks wleeaf and manus-pi
- Fix locale route matching in global firewall - thanks petertornstrand 
- Harden twig security policy - thanks manus-pi

You can read more about all security reports [here](https://www.kimai.org/documentation/bughunter.html#published-vulnerabilities) or grab this [RSS feed](https://www.kimai.org/security.xml) to get notified about new published advisories.

Also involved in this release: kevinpapst, weblate, Andrei Stepanov, aspopovic, Deniiz23, dgesteves, Gabriel, Phil, testecelular and Watchman89

## 2.71.0

Kimai **2.71.0** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.71.0`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.71.0).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

**Compatible with PHP 8.2 to 8.5**

#### Changes

- Remove API password from user profile screen (#6277)
- Deactivate API passwords (#6267) - thanks haxxordan

#### Bugfixes

- Check if API is allowed to set begin (#6275) - thanks Deniiz23
- Use edit permission to check if times can be set via API (#6276) - thanks Deniiz23

#### Maintenance

- Convert user roles from deprecated Types::ARRAY to Types::JSON (#6278)
- Translations update from Hosted Weblate (#6258)
- Dependency updates (#6272)

You can read more about all security reports [here](https://www.kimai.org/documentation/bughunter.html#published-vulnerabilities) or grab this [RSS feed](https://www.kimai.org/security.xml) to get notified about new published advisories.

Involved in this release: kevinpapst, haxxordan, Deniiz23, Olaf Nielsen and yurisatori0312

## 2.70.2

Kimai **2.70.2** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.70.2`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.70.2).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

**Compatible with PHP 8.2 to 8.5**

* Rebuild docker images for ARM - thanks dasrecht

You can read more about all security reports [here](https://www.kimai.org/documentation/bughunter.html#published-vulnerabilities) or grab this [RSS feed](https://www.kimai.org/security.xml) to get notified about new published advisories.

Involved in this release: kevinpapst

## 2.70.0

Kimai **2.70.0** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.70.0`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.70.0).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

**Compatible with PHP 8.2 to 8.5**

#### Features

- Password strength configuration (#6242)
- CSS classes for customization (working contract screen) (#6240)
- Translations update from Hosted Weblate (#6235) (#6253)

#### 🚨 Security

- Prevent internal preferences from being updated via API - thanks sharma19d (#6240)
- Make sure that remembered users cannot skip the password-change wizard - thanks sharma19d (#6240)
- Update security-signature on password-reset and end all active sessions - thanks Tan-JunWei (#6240)
- Added EnvVarProcessor to parse TRUSTED\_HOSTS - thanks dylanzonix (#6246)
- Only the logged-in user can activate 2fa - thanks AzureADTrent (#6240)

You can read more about all security reports [here](https://www.kimai.org/documentation/bughunter.html#published-vulnerabilities) or grab this [RSS feed](https://www.kimai.org/security.xml) to get notified about new published advisories.

Involved in this release: kevinpapst, AgenteGabrielofc, alhyei6si, Anastasija FG, Andrei Stepanov, arifpedia, aspopovic, Michal Várady, oersen,Ph1l0s64, Watchman89

## 2.69.0

Kimai **2.69.0** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.69.0`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.69.0).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

**Compatible with PHP 8.2 to 8.5**

#### Features

- Reset user security signature on change of relevant fields (#6230)
- Allow to switch LDAP/SAML accounts to internal (#6229)
- New choice form type that supports re-ordering and that keeps the saved column order when editing (#6228)
  - Export template column
  - Activity dropdown title pattern
  - Project dropdown title pattern
  - Customer dropdown title pattern
- Login links should always use 2FA (#6228)
- Translations update from Hosted Weblate (#6225)

#### Bugfixes 

- The "Project details" report was not visible for teamleads (#6228)
- Missing "Project details" route did not highlight report menu (#6228)
- Use `DEFAULT_URI` in login-link command to fix "Untrusted Host" (#6228)


You can read more about all security reports [here](https://www.kimai.org/documentation/bughunter.html#published-vulnerabilities) or grab this [RSS feed](https://www.kimai.org/security.xml) to get notified about new published advisories.

Involved in this release: kevinpapst, AgenteGabrielofc, oersen, persianboy, yarons and z0ranf

## 2.68.0

Kimai **2.68.0** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.68.0`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.68.0).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

**Compatible with PHP 8.2 to 8.5**

#### Features

- Dropdowns: visible label length increased to 180 char + scroll to selected element on open (#6222)
- Reports: sticky first column in horizontal tables (#6216)
- Better duration input handling on all duration fields (#6210)
- Shorter duration entry: Interpret ints \< 10 as hours and >= 10 as minutes (#6146)
- User locale: default system setting + format examples in dropdown (#6186)
- API: added endpoint to update invoice (#6184)
- User profile: move "copy to clipboard" button to the left (#6184)
- Customer listing: added optional column to show first the line 1 of the address (#6184)
- Weekly-Hours: button to filter timesheets in "All times" view by the selected user and date-range (#6184)
- Translations update from Hosted Weblate (#6190)

**Timesheet Batch-Update**

- Show form error inline instead of flashing it (#6184)
- Show amount of timesheets  (#6184)
- Validate each timesheet during update (#6184)
- Support the optional `break` field (#6184)

#### Bugfixes

- SAML/LDAP - fix invalid Avatar prevents login (#6223)
- Fix URLs with untranslated locales using subregions (broken user profiles) (#6184)
- API: invoice payment date is a date, not a date-time (BC) (#6184)

#### Security

- Timesheet batch-update: throw if timesheet may not be edited, instead of skipping it (#6184)
- Check team access is possible before checking `*_team_x` and `*_teamlead_x` permissions (#6184)
- Check that the user can view the requested team via API (#6184)
- Validate team access on batch-update form for project and activity (#6184) - thanks Humbertosp
- Unify API and UI checks for the timesheet PATCH action (#6184) - thanks devzephyr
- Improve 2FA auth on remember-me accounts (#6184) - thanks AzureADTrent
- Bind `password-reset` and `system-account` flags to "roles" permission (#6184) - thanks AzureADTrent
- Improve wizard route detection to prevent skipped wizards (#6184) - thanks rach1tarora 
- Remove Docker entrypoint debug tracing - thanks AlpetGexha Xylakant
- Disable password reset if `TRUSTED_HOSTS` is not configured (#6226)

#### Maintenance

- API: preload team members users and preferences to avoid N+1 (#6189)
- Dispatch event on invoice status change (#6184)
- Simplify adding translated API forms via form extension and interface (#6184)
- Cleanup swiss translations (#6184)
- Clarify we do NOT accept raw AI output in security reports (#6184)
- Clarify permission check as code comment to prevent further invalid security reports (#6184)

You can read more about all security reports [here](https://www.kimai.org/documentation/bughunter.html#published-vulnerabilities) or grab this [RSS feed](https://www.kimai.org/security.xml) to get notified about new published advisories.

Involved in this release: Arslan-TR, hacklschorsch, kevinpapst, AgenteGabrielofc, aspopovic, Bartosz Sobótkowski, flytothehighest, mapi68, milotype and stysus

## 2.67.0

Kimai **2.67.0** packaged for Home Assistant OS.

Image: `ghcr.io/estirao/kimai-ha:2.67.0`. Architectures: `amd64` and `aarch64`.

[Official Kimai release](https://github.com/kimai/kimai/releases/tag/2.67.0).

Updating the repository does not upgrade Home Assistant. Keep automatic updates disabled.

Back up Kimai and MariaDB together before updating. A container downgrade does not reverse database migrations.

Basic startup, fresh MariaDB initialization and app-container recreation were tested on both architectures. This is not a test of migration from your existing database or of installed plugins.

#### Official Kimai release notes

**Compatible with PHP 8.2 to 8.5**

- Use timeout in network call, fixes Doctor screen in airgapped environments (#6172)
- Do not hijack the export form for submitting the actual export request, use JS for it (#6172)
- Fix broken redirect on missing permission `edit_team` after using `create_team` (#6172)
- Remove legacy code and deprecate form option (#6172)
- Fix NelmioApiDocBundle warning (#6172)
- Translations update from Hosted Weblate (#6163)
- API: validate recent activity collection limit (#6171)
- Use only translated locales for routes and cache warming (#6148)

You can read more about all security reports [here](https://www.kimai.org/documentation/bughunter.html#published-vulnerabilities) or grab this [RSS feed](https://www.kimai.org/security.xml) to get notified about new published advisories.

Involved in this release: kevinpapst, Roshan931, Amir, chello-dev, flytothehighest, IepIweidieng, Jonathan Carvalho, oersen, Posemartonis, ramuroN, sira3002, Victoria-hogo, doanmanhducz and vintagezero

Las entradas de versiones publicadas se generan automaticamente tras construir y
probar las imagenes. Este archivo inicial no certifica ninguna compilacion.
