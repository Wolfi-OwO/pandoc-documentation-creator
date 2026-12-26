# Changelog

All notable changes to this project, taken from the commit history.

## Unreleased

- Bump pandoc/latex from 3.9 to 3.14 in /docker in the docker group (#7)
- Added the shared Security workflow (#6)
- Switched the views badge to the visitor count that leaves me out (#5)
- Added an anonymous views counter badge to the README (#3)
- Authenticated the gitleaks release lookup so the install no longer fails on rate limits (#2)
- Added a gitleaks secret scan workflow (#1)
- Pointed the install URLs, badges and image names at the real project path, since the old woofi4/public path does not exist
- Bumped PlantUML to 1.2026.10 and ignored the Guava CVE that PlantUML still bundles
- Upgraded Alpine packages in the image build and dropped the trivy ignore list
- Add MIT License
- Clarify instructions for wrapping pictures in raw LaTeX blocks in the diagram cookbook template

## v1.0.2 - 2026-06-21

- Add functionality to download and create diagram cookbook template in project setup

## v1.0.1 - 2026-06-21

- Add diagram cookbook template with examples for various diagram types in Markdown

## v1.0.0 - 2026-06-21

- Fix table header coloring by using \cellcolor for each header cell to prevent issues with wide tables
- Fix table header row coloring by inserting color command inline to prevent blank lines in LaTeX output
- Enhance documentation and templates with TikZ support for neural network diagrams and improve table formatting with ragged2e package
- Update .trivyignore with additional CVE entries and fix image name in build script
- Add diagram cookbook with ready-made recipes for Markdown diagrams
- Add PDF theme support with customizable table styles and colors

## v0.5.0 - 2026-06-01

- Added new .trivy ignore entry for CVE-2026-6732
- Add diagram size filtering and support for max-width attributes in documentation
- Added more ignore ids
- ADDED SUPPORT FOR CONVERTING svgS TO pdf

## v0.4.1 - 2026-04-22

- Added polyglossia to the docker image to support multilingual documents
- Removed unused file

## v0.4.0 - 2026-04-22

- Added new trivy CVES to .trivyignore
- Added de-at
- Added missing xstring package to Dockerfile and added CVE-2026-27456 to .trivyignore and added xstring package to Dockerfile.
- Corrected missing comment %
- Corrected job
- Fixed date metdata
- Corrected date metadata filter path and added test for it in CI pipeline
- Added date-format and date-style metadata handling with a Lua filter, updated templates to support automatic date formatting, and enhanced documentation with detailed comments and structured sections.

## v0.3.2 - 2026-04-05

- Added copy of gitattributes.template to project structure creation in init.sh
- Added normalize file-endings
- Removed skill issue

## v0.3.1 - 2026-04-04

- Rewritten structure
- Fixed exit code 1
- Added needle to extract language keys and styles more robustly, and to handle both quoted and unquoted keys in the alias map.
- Added temporary fix
- Corrected a regex pattern in the verify-language-mappings script to properly match code block identifiers.
- Corrected grep for verify-language
- Removed bash and used sh
- Removed test
- Added more code-captions langauges
- Corrected another mistake
- Fixes issue with counter "none" not defined
- Added more ignores
- Added own list itemsize
- Corrected version to stable
- Corrected tlmgr downloads
- Enhanced ti tlmgr 2026
- Added maintainer
- Removed quickstart
- Formatted file
- Reformatted table
- Changed to MIT License
- Added centering for image tags
- Added svg support

## v0.3.0 - 2026-02-22

- Squashed commit of the following:
- Removed space
- Fixed issue with multiple  code-captions
- Added column support

## v0.2.4 - 2026-02-20

- Removed use of target dir
- Removed unnecessary line from .gitattributes
- Removed buildPDF's unnecessary system out of builddir
- Corrected ReadMe
- Added feature to allow custom titles for list of figures and table of figures
- Set ending to line feed

## v0.2.3 - 2026-02-16

- Added auto break
- Set ident left

## v0.2.2 - 2026-02-16

- Added use of kroki-filer only and customizable toc-depth and section numbering depth

## v0.2.1 - 2026-02-16

- Added math scripts
- Added missing graphicspath

## v0.2.0 - 2026-02-16

- Added install retry logic to tlmgr to handle transient network issues during package installation
- Uses correct version for docker build arg
- Edit LICENCE
- Set the link to latest
- Added how to init
- Added authenticate
- Added artifacts from build\_docker to push\_to\_registry job
- Corrected needs
- Unified jobs
- Added build to tag
- Added to always use the current tag
- Added correct metadata.yml
- Corrected stage
- Added needed job
- Corrected pipeline
- Corrected and remove unneeded files

## v0.1.2 - 2026-02-11

- Added footer and header support

## v0.1.1 - 2026-02-07

- Corrected init.sh
- Added user input for output file and where the documentation files are located. Updated documentation to reflect this change.
- Added own user config

## v0.1.0 - 2026-02-07

- Added correct tag
- Corrected release notes
- Resolve "Fix bugs in documentation creator"
- Removed extends
- Corrected stage
- Added new trivy ignore entry for CVE-2025-62408
- Unified test and scan into one stage
- Added trivyIgnore CVES
- Added inline code
- Force color for inline
- Removed redundant languages
- Corrected to correct docker paths
- Corrected paths
- Set exit-code to 1
- Removed code-quality
- Added rules
- Corrected jobs
- Added security and validation stage
- Added improvement for tables and set line-break for coding blocks
- Fixrd command
- Added create\_release also run if test\_docker is not there
- Added line-break
- Added table support
- Added safer inline
- Added calc package
- Added corrected buildPDF file
- Set listings to true
- Rewrite image\_tag with version
- Test run only for mr and default branch

## v0.0.1 - 2026-02-06

- Corrected release\_notes
- Fixed command
- Fixed job
- Made container\_scanning relative
- Added correct file
- Container scanning
- Corrected container scanning
- Removed tag docker-runner
- Removed unecessary jobs
- Fixed bug
- Added error back
- Fixed jobs
- Corrected spelling
- Added correct container scanning
- Added references examples

## v0.0.2 - 2026-02-05

- Resolve: set-sast-config-1
- Added thank you note at end of advanced documentation example
- Corrected image and added report support
- Added container scanning
- Added correct artifact

## v5.0.1 - 2026-02-05

- Corrected image\_tag
- Fixed error

## v5.0.0 - 2026-02-05

- Improved init script
- Fixed listing for code-blocks and added example for referencing
- Corrected syntax
- Added new listings

## v4.0.0 - 2026-02-05

- Added autonomious build system

## v3.2.0 - 2026-02-03

- Added kroki filter back
- Added use of kroki

## v3.1.1 - 2026-02-02

- Corrected vars
- Corrected ci job
- Switched to release-cli

## v3.1.0 - 2026-02-02

- Corrected reasign of variable
- Corrected tag regex

## v3.1.0.0 - 2026-02-02

- Correct syntax
- Matched last sequence 0 or 1
- Added note for vscode settings
- Added missing directory creation
- Added template and settings file
- Added removal of init script at the end of the process
- Added spinner to docker pull
- Added test
- Added build and save for CI/CD pipeline
- Added badges
- Moved init.sh to top level dir
- Corrected mistakes

## v3.0.1.3 - 2026-01-28

- Corrected

## v3.0.1.2 - 2026-01-28

- Optimized gitlab ci yaml file
- Added missing rule

## v3.0.1.1 - 2026-01-28

- Added another rule
- Fixed correct display of release notes

## v3.0.1 - 2026-01-27

- Added pre-warm
- Corrected image name
- Removed test

## v3.0.0 - 2026-01-27

- Moved the file to the correct location.
- Fixed missing mermaid filter
- Restructured project

## v2.2.0 - 2026-01-27

- Fixed syntax error
- Removed filter
- Added missing defaults.yaml

## v2.1.0 - 2026-01-27

- Added missing wrapper
- Removed hard-coded version
- Removed version file
- Added build args
- Corrected init.sh url
- Removed filter error
- Added init script

## v2.0.0 - 2026-01-27

- Added check for correct tag
- Added mermaid support
- Added first version of pandoc document creator
- Added year and name in copyright line
- Initialized from 'GitLab CI/CD components' project template
