For building a bob release, one has to go through the following tasks:

1. If the release does break the API (i.e., changes an API that has already been published), open a new branch for developing fixes for this release; Otherwise, you are building a bug-correcting release in which case you should skip this step.
2. After building the release, create a copy of the databases in a web-accessible location
3. Upload new packages to the Ubuntu Biometrics PPA (https://launchpad.net/~biometrics/+archive/bob/) using the `dput` command as explained at `<source>/debian/howto-build.txt` file. To do this, follow these instructions:
   * Update the version number at the `<source>/debian/rules` file.
   * Change the BOB_DATABASE_VERSION at the `<source>/debin/rules` file.
   * Summarize the build changes at `<source>/debian/changelog` file. Always publish your package for the latest version of 
     Ubuntu
   * Build the source package with `debuild -S` as explained at the howto
   * Upload the package to launchpad
   * Note: Remember to remove the directory `cxx/visioner/project` before building the debian packages, or it will be shipped as well with the distribution and it should not be released until we settle some licensing issues.
4. Modify the Portfile build instructions accordingly.
5. Modify our homepage to include a link to the new release.
6. Modify our wiki page home to include a link to the new release.
7. Announce the new release through appropriate channels (mailing lists, twitter, etc).