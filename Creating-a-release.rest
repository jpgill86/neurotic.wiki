Releasing to PyPI
-----------------

#. Gather closed issues and pull requests related to the release into a GitHub milestone:

   https://github.com/jpgill86/neurotic/milestones

#. Create a branch called "release-X.X.X" using the real release number.

#. In the docs, add a change log entry referencing each notable PR and issue (remember to add a link from ``releasenotes.rst``!)

#. In ``setup.py``, set ``IS_RELEASED = True`` and set the new version number.

#. Commit these changes to the branch with the message "Prepare release X.X.X", push the branch to GitHub, and open a pull request.

#. Wait for all tests to pass:

   https://travis-ci.com/jpgill86/neurotic

#. If tests are OK, do not merge yet, since you should first verify PyPI is happy with your changes. On your local machine, delete any old build directories::

       cd neurotic
       rm -rf build dist neurotic.egg-info

#. Build for distribution::

       python setup.py sdist bdist_wheel

#. Upload the build artifacts to PyPI's test server::

       twine upload --repository-url https://test.pypi.org/legacy/ dist/*

#. Verify the test release looks OK:

   https://test.pypi.org/project/neurotic/

#. If PyPI is OK, merge the pull request **with commit name "Release X.X.X"**.

#. Verify that the new release notes built correctly:

   https://neurotic.readthedocs.io/en/latest/releasenotes.html

#. If the docs are OK, tag the PR merge commit with the release number and push the tag to GitHub.

#. Mark the new release as an active version on Read the Docs so that an archive of the docs for the current version is available in the future even after later releases (this may be done automatically):

   https://readthedocs.org/projects/neurotic/versions/

#. If all is well, rebuild the package (to get post-merge ``git_revision``) and upload to the official PyPI server **(THIS CANNOT BE UNDONE OR OVERWRITTEN)**::

       rm -rf build dist neurotic.egg-info
       python setup.py sdist bdist_wheel
       twine upload dist/*

#. Verify the official release looks OK:

   https://pypi.org/project/neurotic/

#. In ``setup.py``, set ``IS_RELEASED = False`` and increment the version number to the next minor release.

#. Commit these changes directly to master with the message "After release" and push to GitHub.

#. Create a GitHub release from the pushed tag containing the release notes:

   https://github.com/jpgill86/neurotic/tags

#. Close the milestone and create a new one for the next minor release:

   https://github.com/jpgill86/neurotic/milestones

Rebuilding for conda-forge
--------------------------

#. In your fork of `conda-forge/neurotic-feedstock <https://github.com/conda-forge/neurotic-feedstock>`__, create a branch called "build-X.X.X" using the real release number.

#. Edit the feedstock's ``meta.yaml`` file by:

   #. updating the version number
   #. updating the sha256 (which can be obtained for the ``tar.gz`` file `here <https://pypi.org/project/neurotic/#files>`__)
   #. resetting the build number to 0

#. If any other changes to the build recipe are required, make those now.

#. Commit these changes to the branch with the message "Build for release X.X.X", push the branch to GitHub, and open a pull request.

#. Post ``@conda-forge-admin, please rerender`` in the pull request and wait for the bot to update the recipe.

#. Make sure the checklist in the pull request's initial post is complete.

#. Wait for all tests to pass:

   https://dev.azure.com/conda-forge/feedstock-builds/_build?definitionId=8417&_a=summary

#. If tests are OK, merge the pull request.

#. The new build should appear on Anaconda Cloud fairly quickly:

   https://anaconda.org/conda-forge/neurotic/files

   but the index of the CDN that distributes the build may take a little longer to sync with it. The last time it was updated can be checked using this command:

   ``curl https://conda-static.anaconda.org/conda-forge/rss.xml -s 2>&1 | head -10 | tail -1``

   If this takes a very long time (many hours), you can post on Gitter to see if anyone is available to force the CDN's index to update:

   https://gitter.im/conda-forge/conda-forge.github.io

Constructing installers
-----------------------

#. Update the `jpgill86/neurotic-constructor <https://github.com/jpgill86/neurotic-constructor>`__ recipe with the new version number, and any other required changes.

#. Build an installer for the current platform::

       cd neurotic-constructor
       constructor

#. Add the date to the installer (e.g., ``neurotic-1.2.0-2019.12.06-Windows-x86_64.exe``).

#. Upload the installer to the new GitHub release page:

   https://github.com/jpgill86/neurotic/releases