![Git flow](https://user-images.githubusercontent.com/9577482/197961284-41eb3e9c-fe7a-46bf-b3ef-81f370c2b06d.svg)

Current approach for git management is:
- root branch is `master`
- each feature/fix etc should be developed in separate branch preferable branch name like `feature/ability_to_send_message_reply` or `fix/content_constrains`
- as far as work finished, ensure your branch contains latest changes from `master` and create pull request
- after pull request approved, use "Squash and merge" option

Every service should have at least 3 actions:
- merge request validation - source code analysis and testing. Runs on pull requests to `master` or push to existing pull request
- release beta - source code analysis, testing and releasing image with `beta` tag. Should be runned manually
- release stable - source code analysis, testing and releasing image with two tags `latest` and `version` eg v1.2.3. Runs on new tag creation