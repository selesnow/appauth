# Find a user by autologin token

Returns the user only if the token exists, is not revoked and has not
expired, and the user exists, is not blocked and is not required to
change the password (after a password change the user must log in
again). The role is taken from the database at the time of the check.

## Usage

``` r
aa_find_session_user(conn, token)
```

## Arguments

- conn:

  Database connection.

- token:

  Token from the cookie.

## Value

A list with `login` and `role` fields, or `NULL`.

## Examples

``` r
if (requireNamespace("RSQLite", quietly = TRUE)) {
  conn <- DBI::dbConnect(RSQLite::SQLite(), ":memory:")
  aa_init_db(conn)
  aa_create_first_admin(conn, "boss", "boss-password")
  token <- aa_issue_token(conn, "boss")

  # an unknown token gives NULL
  aa_find_session_user(conn, "unknown-token")
  # a valid token gives the user
  aa_find_session_user(conn, token)
  DBI::dbDisconnect(conn)
}
```
