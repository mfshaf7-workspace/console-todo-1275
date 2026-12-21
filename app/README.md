# Little List

Little List is a standalone browser app: add tasks, check/uncheck completion,
delete a task and reload without losing accepted changes. It starts empty and
uses only synthetic tasks entered by the operator. HTML, CSS and ES modules;
no package installation, account, server API, external asset or model required.

Persistence is browser-local, not cloud or client-grade storage. The read-only
Preview server does not receive task text. Failed storage writes leave the
visible list unchanged; malformed saved data is retained and editing pauses.
No data reset/migration is silently performed.

## Checks

From the [repository root](../README.md), run `npm test` to check task changes,
saved data and list limits. Run `npm run test:browser` separately with the
browser dependencies installed to check the app in a browser.
