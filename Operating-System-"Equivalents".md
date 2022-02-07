Starting an ongoing list as I move between systems a lot, but mostly do development on Windows.

## Native text editors

Some additional setup is required to save HTML with TextEdit. Notepad and TextEdit have inverse approaches. Notepad makes no attempt to format code and treats content as plain text. By default, TextEdit will format HTML and you'll wonder why your code is appearing verbatim.

| Windows | Linux | Mac
| - | - | -
| [Notepad](https://en.wikipedia.org/wiki/Windows_Notepad) | ❔ | [TextEdit](https://support.apple.com/guide/textedit/work-with-html-documents-txted0b6cd61/1.17/mac/12.0)

## Common commands

| Task | Windows | Linux
| - | - | -
| Retrieve content via an HTTP request | [Invoke-WebRequest](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.utility/invoke-webrequest?view=powershell-7.2) *Note PowerShell `curl` is alias to this, but must use `Invoke-WebRequest` flags: `curl -method 'POST' -uri http://localhost:8000/test -contenttype 'application/json' -body '{"msg": "testing"}'` | `curl`