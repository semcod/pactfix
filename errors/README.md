# Error Catalog — semcod/pactfix

Consumer error catalog required by `wellmanifest/logs` for `semcod/pactfix`.

## Operational Error Surface

`semcod/pactfix` combines the Python analyzer (`pactfix-py/`), Node.js tooling (`pactown-js/`), and HTTP server (`server.py`). Diagnostics are emitted as analyzer rule findings, HTTP status responses, Python exceptions, and CLI exit codes rather than custom structured error codes.

## Emitted Structured Error Codes

| Code | Runbook | Summary |
| --- | --- | --- |

## Runbook Registration Rule

Whenever `semcod/pactfix` introduces a custom structured error code `{CODE}`, register it in the table above with a matching `errors/{CODE}.md` runbook.
