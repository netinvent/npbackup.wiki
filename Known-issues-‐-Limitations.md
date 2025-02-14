## GUI limitations
- When loading the GUI app under windows, we need to load then hide the console in order to be able to capture stdout for upgrades. This delays the GUI start a little.

## Legacy limitations

When using windows-x86-legacy builds, there are two limitations that cannot be solved easily:
- Upgrading from the GUI will fail due to not being able to catch console input
- Excluding cloud files will work less well because we're using regexes in hope to catch cloud exclusions whereas restic 0.18 has an option to exclude cloud files