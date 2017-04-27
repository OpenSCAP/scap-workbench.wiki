This helps me to prevent mistakes when releasing new versions.

Release:

1. Check whether we need to update doc/user_manual.adoc with new text or screenshots, depends on what changed in the version
1. cd build; make cppcheck; cat cppcheck.txt - review the cppcheck output for issues that are horrible = release blockers or easy to fix - we can fix them before the release quickly
1. Check version in CMakeLists.txt - SCAP_WORKBENCH_VERSION_*
1. git tag; git push --tags
1. cd build; make package_source
1. make sure the tarball contains doc/user_manual.html
1. scp scap-workbench-x.x.x.tar.bz2 fedorahosted.org:scap-workbench
   (it will be listed on https://fedorahosted.org/releases/s/c/scap-workbench/)
1. Update the webpage
1. Upload new manual
1. Update the openscap portal version redirects (Dashboard -> Tools -> Redirection)

GitHub issues:

1. Mark the appropriate milestone as finished
1. Make sure there is another milestone for the next version and that it is the default milestone

Mailing list:

1. announce it on the open-scap mailing list

Fedora:

1. Build for rawhide
1. Build and push bodhi updates

COPR:

1. Build for COPR repo: https://copr.fedorainfracloud.org/coprs/openscapmaint/openscap-latest/builds/

Version bump:

1. CMakeLists.txt - SCAP_WORKBENCH_VERSION_*
