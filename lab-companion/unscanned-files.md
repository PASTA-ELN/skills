# Files and folders not in the database

They do not always need a scan. Decide per folder:

- **Research data that belongs to the project:** scan the project.
- **Material that does not belong in the notebook** (downloads, literature, software, learning material, caches):
  exclude the folder from scans. Select it, open Details > Actions > Exclude folder from scans; this needs the
  Advanced details level in the configuration and creates a `.pastaELN_ignore` file. Excluded folders are no longer
  reported; their existing database entries stay, so remove entries that are no longer wanted.
- **File types that never belong in the notebook:** add a pattern to the scan exclusions in Other > Configuration.
- **Folders full of working files** (e.g. a LaTeX manuscript with .tex, .aux, .log, .bbl, .synctex.gz files):
  every file appears in the verify report and hides the findings that matter. Move them into a folder that is
  excluded from scans:
  1. In PASTA-ELN, create a new folder in the project, e.g. "Manuscript".
  2. Exclude this new folder from scans (Details > Actions > Exclude folder from scans).
  3. On disk, move all working files from the old folder into the new one.
  4. In PASTA-ELN, delete the old folder.
  5. Scan the project, so that the database matches the disk again.
  Afterwards the working files stay with the project, but are no longer reported.
