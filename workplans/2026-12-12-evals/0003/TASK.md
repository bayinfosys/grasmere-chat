# Running the evals

evals/README.md gives the commands to install, run and read the evals,
from the registry and from a clone.

Effects:

- the README's Running section: `registry add`, `application install
  evals`, `cache populate evals`, `application start evals`,
  `application logs evals`, and `application status evals` for the
  exit code
- from a clone, `marigold application start ./evals` runs the edited
  directory
- where the outputs land on the host: the applications directory
  under the storage location, evals/outputs
- the checks: the `expect` field, its two kinds, and reading the
  scores in summary.md

Depends: 0000, 0001, 0002
Change: docs
Audience: users
