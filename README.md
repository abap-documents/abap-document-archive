# abap-document-archive

> **Moved.** `zabapdoc_cl_adoc_archive` is part of [abap-output](https://github.com/abap-documents/abap-output) from its 0.5, with the same name and interface. New installations use that repository. This repository stays for its existing tags. If this package is installed, remove it before pulling abap-output 0.5, so that the class belongs to one package only. The Python simulation `archive.py` moved with it to `worker/`.

Versioned business document archive with approvals, retention and delivery history for ABAP.

Check state transitions before recording an event. An empty result rejects the action.

Install the tagged source with abapGit in its own package. Use the paired -702 tag on older systems. Run `npm ci` and `npm test` on Node 22. Checks use synthetic data and transpiled ABAP. Target system activation remains unverified.

## Local simulation (Python 3.11+, SQLite 3.38+)

Run `python3 -m unittest`. Use a private database and synthetic files only.
The actor is supplied by the caller. Database administrators can change the database.
This is a local audit trail without authentication, legal retention guarantees or provider delivery.
An issue records release of bytes to the caller. Repeating it reissues the same revision.
Cancel before purge. Retention blocks early purge and events survive removal.

```python
from archive import Archive
from pathlib import Path
from preview import prepare  # add abap-output/worker to PYTHONPATH

a = Archive("demo.db")
rev, sha = a.store("I42", Path("studio.zip").read_bytes(), "author")
a.record("I42", rev, sha, "reviewer", "approve")
with open("issued.zip","xb") as f:
    f.write(a.record("I42", rev, sha, "operator", "issue"))
prepare("issued.zip", "preview-folder")
a.export("I42", rev, sha, "evidence.zip")
a.db.close()
```
