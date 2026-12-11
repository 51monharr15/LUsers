# LUsers

A single admin page (`lusers.php`) that lists the members of the Flarum forum at stroke.logicalmodel.net: username, nickname, joined date and last seen, with sortable columns and paging.

It reads the database settings from a `config.php` in the same folder on the server. `config.php` holds passwords, so it is never committed.

The `.cursor/` folder is Cursor's local test setup: a throwaway MariaDB database seeded with sample users.

Moved here from SIG-Stakeholder-Database on 11 December 2026. It has nothing to do with the stakeholder database.
