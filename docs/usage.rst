=====
Usage
=====

To use cdown in a project::

	import cdown

Checking for unowned files
--------------------------

Run ``cdown ls-files --unowned`` to print tracked paths without a matching
owner. This includes paths where a later pattern clears an earlier owner.
For example, ``cdown ls-files --unowned docs/`` limits the check to paths
containing ``docs/``. The command exits with status 1 if it lists any paths
and 0 if all selected files have owners.
