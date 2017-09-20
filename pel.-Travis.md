# Travis-CI workflow

We use [Travis-CI](https://travis-ci.org/) to build the site after comitting to the master branch.

The workflow is outlined in [.travis.yml](https://github.com/openradar/openradar-landing-page/blob/master/.travis.yml). It is similar to the local workflow, cloning the repo, initializing submodules, installing dependencies, render the page by `make html` and uploading by `make github`.

Upload is made using [openradar-bot](https://github.com/openradar-bot) which has write access to [openradar.github.io](https://github.com/openradar/openradar.github.io) where the final `html-code` is stored.