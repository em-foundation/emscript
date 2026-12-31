# Publishing the EM•Script CLI

Commit your changes and push `dev` in `em-foundation/emscript`. This triggers **Build npm package**. To package an existing `dev` commit, run the workflow manually from the Actions tab with `dev` selected. [Workflow runs](https://github.com/em-foundation/emscript/actions/workflows/build-npm-package.yml)

The workflow builds with Node.js 24 and runs `npm pack`. It uploads `emscript-cli-<version>.<UTC timestamp>.tgz` to the `resources` GitHub release and tags the source commit `<version>.<UTC timestamp>`. It takes the base version from `package.json` and adds a UTC timestamp in `YYYYMMDDHHMM` format. You can keep the same base version for a fresh build. [Workflow source](.github/workflows/build-npm-package.yml) · [Release assets](https://github.com/em-foundation/npm-packages/releases/tag/resources)

To use the new build in EM•porium, set its `emscript-cli` dependency in `package.json` to the new tarball URL and run `npm install` to refresh `package-lock.json`.
