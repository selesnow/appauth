## Update from 0.10.0 to 0.13.3

This is an update of appauth, first released on CRAN as 0.10.0 today. It
provides login, user management and access control for 'shiny' applications
stored in 'SQLite' (the default), 'DuckDB', 'MySQL' / 'MariaDB' or
'PostgreSQL'.

The reviewer asked us to fix unexecutable code in
`man/aa_find_session_user.Rd`. The example is now executable: it opens an
in-memory 'SQLite' database, creates an administrator, issues an auto-login
token and calls `aa_find_session_user()` with a wrong and with a valid token.
While fixing it we removed every `\dontrun{}` block from the package: examples
now run on an in-memory database or in a temporary directory, and the 'shiny'
module examples are complete small applications wrapped in `if (interactive())`.

New since 0.10.0: optional self-registration and automatic creation of
non-admin accounts for verified 'Google' users (0.11.0), server-side `HttpOnly`
one-time tickets for the auto-login and OAuth state cookies with database schema
version 11 (0.12.0), mandatory 2FA for selected roles (0.13.0), the
`email_required` setting (0.13.1) and documentation fixes (0.13.2, 0.13.3).
All new settings are off by default.

## Test environments

* Local: Windows Server 2022, R 4.6.1
* win-builder: R-devel (2026-12-10 r91053 ucrt)

## R CMD check results

win-builder (R-devel): 0 errors | 0 warnings | 1 note

* NOTE: "Days since last update: 0" - the first version (0.10.0) was published
  on CRAN today, and this update fixes the issue from the reviewer's remark and
  adds features developed while the first submission was in the queue.

Local `R CMD check --as-cran`: everything passes except the PDF manual, which
cannot be built on this server (no LaTeX installed).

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
