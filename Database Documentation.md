## MongoDB Collections

`accounts` = tokens \
`users` = general user info (permissions, personal email account)
`profiles` = customizable profile information (linkable to uni and personal emails)

## User

`sign_in_user` account that user uses to register; should be silliman; kept vague for manual access users

`permission_level`

- `-1` No access
- `0` Permanent read access only
- Assigned at signup
  - permission level `1` to Silliman Accounts.
  - permission level `0` for Personal Accounts.
- `2` for moderator account
  - can hide posts
- `3` for admin accounts (research chairpersons)

  - can freeze accounts
    - force read only
  - can hide posts
  - can assign permissions
    - by default only 2 admin accounts can be assigned
  - can backup database (???)
    `personal_email` allows user access even after graduation (incase university deletes account)

- server checks sign_in_user or personal_email for permission level

`last_submission_time` unix timestamp

`rate_limit` int; submissions per day; default 5

- -1 for every new post until 1 is reached
  - allows new users to backtrack their papers and submit past papers
- calculates `last_submission_time` before allowing Create Operation
- Admin can be contacted for mass upload if need

`isFrozen` bool; prevents CUD of own works for abusive accounts. Used for Silliman accounts.

`favorites` list of uuids; posts that have been favorited by user

### SIDE NOTE

- owner of posts
  - can delete
    - temp hide
      - for temporary concens
    - edit (60 days)
    - delete own posts
- co-authors
  - can are prompted to contact owner or admin if they have not consented to posting
- By default...
  - **posts cannot be deleted** by admin. This is to ensure all evidences for abuse are stored.
  - **Accounts cannot be banned**. Only put to read-only. Prevents misuse.
- Access to
  - delete post/ban accounts can only be done in the database itself

## Paper

- `hidden` variables are ranked in-order of priority
  - `hidden_by_admin` bool; can be hidden for concerns
    - if true, paper cannot be unhidden by user
  - `hidden_by_user_until` bool; user input; discourages permanent hiding of papers

---

- `title`
- `authors`
  - list, email format only
- `abstract`
- `adminTags`
  - `admin_` tags
    - syntax `HEX COLOR`, `_Text`
    - UI will put admin\_ in the top
      - should be a list of priorities that could be easily edited
      - reject user input
      - reject in requests
- `tags`
- `department`
- `status`
  - 0 = Draft
    = Date = Done
  - Draft, Done (Date)
    - date submitted/published
    - default to Draft
- `created`
- `last-modified`

---

- `declaration`
  - list/dict format? (to make it upgradable without breaking the entire codebase)
    - `authors-awareness`; bool
    - `access-link`; string
    - `contactable`; bool
      - `email`; string visible if enabled contactable
    - `urec-approved`; bool
  - other permission information
  - structured format?
- `status`
  - admin accessible
  - for future update
- `meta`
  - `upvotes`
  - `favorite`
