## Introduction

This document describes the Move.mil developer team's approach to efficiently and securely developing, testing, reviewing, and deploying the website's source code. Future development teams should consider this workflow a framework for implementing and improving their own development processes.

**Table of Contents**

- [Developer Workflow](#developer-workflow)
- [Developer Tools](#developer-tools)
- [Additional Developer Documentation](#additional-developer-documentation)

## Developer Workflow

The code powering Move.mil is developed in the open using GitHub. The repository (along with [commit history](https://github.com/deptofdefense/move.mil/commits), [issues](https://github.com/deptofdefense/move.mil/issues), and [pull requests](https://github.com/deptofdefense/move.mil/pulls)) is available at [github.com/deptofdefense/move.mil](https://github.com/deptofdefense/move.mil).

- Updates or new features are developed in [feature branches](https://github.com/deptofdefense/move.mil/branches).
- The test suite is updated or augmented to reflect changed or new functionality.
- Using GitHub pull requests, the feature developer solicits feedback from teammates.
- Branches and pull requests are built automatically by [Travis CI](https://travis-ci.org/deptofdefense/move.mil) with build statuses reported to a dedicated Slack channel.
- Reviewed code is merged into the `master` branch which is then automatically built by Travis CI.
- Successful builds of the `master` branch are automatically deployed to a staging environment hosted using Amazon's Elastic Beanstalk.
- For production deploys, code is merged to a separate, protected `production` branch. Code merged and pushed to this branch is automatically built by Travis CI. Successful builds are deployed to a production environment hosted using Amazon's Elastic Beanstalk.

## Developer Tools

The Move.mil team uses the following tools to test and secure the website's codebase:

- Test suite: [Rspec](http://rspec.info) (run with `bin/rspec`)
- Static code analysis: [RuboCop](http://rubocop.readthedocs.io) (run with `bin/rubocop`)
- Static vulnerability scanning: [Brakeman](https://brakemanscanner.org) (run with `bin/brakeman`)
- Dependency vulnerability scanning: [Snyk](https://snyk.io) (see results on [snyk.io](https://snyk.io/test/github/deptofdefense/move.mil))

## Additional Developer Documentation

- [JSON Data Structures](https://github.com/deptofdefense/move.mil/wiki/JSON-Data-Structures)
- [NGINX Configuration](https://github.com/deptofdefense/move.mil/wiki/NGINX-Configuration)
- [Working with Seed Data](https://github.com/deptofdefense/move.mil/wiki/Working-with-Seed-Data)
