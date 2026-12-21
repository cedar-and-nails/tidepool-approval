# Tidepool approval page

The page that Supabase's OAuth server sends a person to when Claude, or
another MCP client, asks to use their Tidepool. One page serves every
Tidepool project: a project's Site URL is this page's address followed by
the project's reference, and the page reads the reference from its own
address.

Do not edit these files by hand. They are built in the tidepool repository
with `npm run approval-page -- <folder>`, from `packages/core/approval-page`.
`404.html` is the same page, because the page is reached at
`/<project reference>/consent`, which is no file here.

Served with GitHub Pages from the main branch, root folder.
