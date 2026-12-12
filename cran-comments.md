## Resubmission

This is a resubmission of appauth 0.13.3. The note about unexecutable code
referred to the example in `man/aa_find_session_user.Rd`. It showed code inside
`\dontrun{}` that could not be run even if the block were executed: `conn` and
`input` do not exist there, and the body of the `if` block was only a comment.

The example is now executable: it opens an in-memory 'SQLite' database, creates
an administrator, issues an auto-login token and calls `aa_find_session_user()`
with a wrong and with a valid token.

While fixing it we removed every `\dontrun{}` block from the package:

* the examples of `aa_issue_token()`, `aa_find_session_user()`,
  `aa_revoke_token()`, `aa_user_session_valid()`, `aa_require()` and
  `aa_install_skills()` now run on an in-memory 'SQLite' database or in a
  temporary directory;
* the examples of the 'shiny' modules (`aa_auth_server()`,
  `aa_users_server()`, `aa_password_server()`, `aa_totp_server()`,
  `aa_session_connection()`, `aa_session_guard()`, `aa_register_module()`) are
  now complete small applications wrapped in `if (interactive())`.

No exported function, API or database schema changed. Only help pages, `NEWS.md`
and the bundled AI skill references (regenerated from the help pages) are
affected.

## Submission

This is a documentation patch of appauth 0.13.3. appauth provides login, user
management and access control for 'shiny' applications. It stores users in
'SQLite' (the default), 'DuckDB', 'MySQL' / 'MariaDB' or 'PostgreSQL'.
Version 0.13.3 makes all manual page examples executable. Previous releases:
0.11.0 added optional self-registration and automatic creation of non-admin
accounts for verified 'Google' users, 0.12.0 moved the auto-login and OAuth
state cookies to server-side `HttpOnly` one-time tickets (schema version 11),
0.13.0 made 2FA mandatory for selected roles and 0.13.1 added the
`email_required` setting. All new settings are off by default.

## Test environments

* Local: Windows Server 2022, R 4.6.1

## R CMD check results

0 errors | 0 warnings | 2 notes

* NOTE: "CRAN incoming feasibility" — a resubmission on the day of the previous
  release (as requested by the reviewer).
* NOTE: "checking relative paths in package URLs" — the local check reports
  `inferior call failed`, because this server cannot make the network request
  used by that check. The package URLs are unchanged.

## Notes for the reviewer

* The default language of the user interface texts and messages is English.
  Russian texts are available through `aa_texts("ru")`. They are stored in
  `R/texts-ru.R` as `\u` escapes, so the R code is pure ASCII.
* The test suite runs on 'SQLite' by default. The other supported databases
  ('DuckDB', 'MySQL' / 'MariaDB', 'PostgreSQL') are tested only when the
  corresponding driver and server are available (see `tests/testthat/helper-db.R`),
  so no external service is needed to check the package on CRAN.
* The tests do not write outside the temporary directory.
  `aa_install_skills()` copies files only to the directory given by the user
  (or the current project) and refuses to overwrite existing files by default;
  its example uses a temporary directory.
