# Matched iOS source promotion

On `dev141`, the Hybrid pod follows `branch="dev141"`, alongside the other native SDK pods. The companion Package CLI continues to select a reviewed immutable Plugin commit. An app's `Podfile.lock` records the resolved pod commits; retain those exact revisions with consumer validation results.

Merge coordinated Hybrid changes before promoting the Plugin and Package defaults. Verify a fresh consumer installation through the declared upstream Git URLs and record the actual Hybrid and native SDK revisions. Keep the selected Plugin commit reachable.

Review branches may temporarily reference unpublished companion commits. Before promotion, merge the companion changes and restore the intended release-branch selection. If the Plugin merge changes the commit selected by Package, update Package to the final upstream revision and repeat fresh-consumer installation. Local source overrides or Git URL mappings verify only the mapped source set and do not establish public availability.

## Parser workflow promotion

The default-branch CI bootstrap covers numbered release branches while the parser tests remain on the upgrade branch. The workflow shipped with those tests covers `dev`, numbered release branches and `master`; promote that workflow together with its test script and dependencies. This avoids running an absent test harness on the older default branch. The manual route requires the requested PR's exact reviewed commit SHA before installing dependencies or running tests.
