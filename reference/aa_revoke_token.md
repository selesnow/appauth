# Revoke an autologin token

Needed on logout: the cookie in the browser stops working afterwards.

## Usage

``` r
aa_revoke_token(conn, token)
```

## Arguments

- conn:

  Database connection.

- token:

  Token from the cookie.

## Value

The number of revoked tokens (0 or 1), invisibly.

## Examples

``` r
if (requireNamespace("RSQLite", quietly = TRUE)) {
  conn <- DBI::dbConnect(RSQLite::SQLite(), ":memory:")
  aa_init_db(conn)
  aa_create_first_admin(conn, "boss", "boss-password")
  token <- aa_issue_token(conn, "boss")

  # on sign-out the token is revoked and stops working
  aa_revoke_token(conn, token)
  aa_find_session_user(conn, token)
  DBI::dbDisconnect(conn)
}
```
