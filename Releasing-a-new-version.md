Here are the steps for creating a new release of the common media library:
- Make a branch off of main, usually named `release/{VERSION}`
- Run the version script to update all of the package configs: `npm run ver {VERSION}`
- Add the release date to the `CHANGELOG` and move any items in the "Unreleased" section into the new release
- Create a PR against `main`
- Once the PR is merged, run the [Publish Github Action](https://github.com/streaming-video-technology-alliance/common-media-library/actions/workflows/publish.yml). This will:
    - Publish the lib to NPM
    - Generate and deploy the API docs
    - Create draft release notes
- Review the draft release notes on the [Release page](https://github.com/streaming-video-technology-alliance/common-media-library/releases), and click "Publish Release"