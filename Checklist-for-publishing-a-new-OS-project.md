Before you publish any repository under the Kentico organization on GitHub, please go through this checklist and make sure the repository is up to Kentico's standards.

* [Repository name](#Repository-name)
* [Dedicate a maintainer](#dedicate-a-maintainer)🔒
* [Fulfill Community profile](#community-profile)🔒
* [Set up GitHub features](#github-features)🔒
* [Set Expectations](#expectations)🔒
* [Add badges](#badges)
* [Add Google Analytics](#google-analytics)
* [Add automatic tests](#tests)❔
* [Set up Continuous Integration](#continuous-integration)❔
* [Protect Master Branch](#protect-the-master-branch)
* [Add collaborating teams](#add-collaborating-teams)🔒
* [Define release process](#releases)

# Repository name

Set repository name according to the [Naming conventions](../Naming-conventions).

# Dedicate a maintainer
- _🔒 Required for private repositories too_

It's essential to decide who's going to be responsible for the repository. Every repository needs to have an owner (a person or a team) who will actively:

- respond to issues
- review, test, and merge pull requests (PR must not be left without a response longer than a day)
- take care of CI
- release new versions, etc.

Mark this user into the [CODEOWNERS](https://help.github.com/articles/about-code-owners/) file. See an [example](https://github.com/Kentico/KInspector/blob/master/.github/CODEOWNERS).

# [Community profile](https://help.github.com/articles/about-community-profiles-for-public-repositories/)
- should be "all green"
- please note that it's available only for public repos and not for forked repos
![Green community profile](https://i.imgur.com/DVRjA41.png)

## Description, website and topics
- _🔒 Required for private repositories too_

Fill in basic information about the project to make it easy to find it.
![Topics](https://i.imgur.com/4lNqMK6.png)

In case of private repositories, add a "private-repository" tag.

## README (Documentation)
- _🔒 Required for private repositories too_

README should contain:

- installation instructions
- basic demonstration of usage
- code examples (if applicable)

More complex topics and examples can be covered in separate articles in GitHub Wiki (or an external system such as ReadTheDocs).

## Contributing	
From the README or CONTRIBUTING files, it should be clear:

- how to set up the project in order to contribute
  - this may include creating a PowerShell or other (e.g. build) script to make it easy for the contributors
- what kind of contributions are accepted and welcome
- what's the definition of done (use PR templates)
- which communication channels should be used to get in touch with the maintainer

## License
Use the MIT license. If you want to use a different license, please contact the [community team](mailto:developerscommunity@kentico.com).

## Issue & pull request templates & Code of Conduct
Use [https://github.com/Kentico/oss-automation](https://github.com/Kentico/oss-automation) to automate creation of the templates.

# GitHub features
- _🔒 Required for private repositories too_
Decide which features you turn on or off. This will help set expectations.

![GH Features](https://i.imgur.com/i6PICQv.png)

# Expectations
- _🔒 Required for private repositories too_

You should make clear:
- what kind of support users can expect (README)
  - GH issues vs. StackOverflow, etc.
- how to submit bugs (README + Issue/PR templates)
- what the future of the project is and whether it's actively developed (set up a [project/backlog](https://github.com/Kentico/delivery-sdk-net/projects) or [archive](https://help.github.com/articles/archiving-a-github-repository/) a repo that's no longer being developed)

In case of private repos, please add the following note to the top of the README:
> 🛈 This repository contains Kentico's internal code that is of no use to the general public. Please explore our [other repositories](https://github.com/Kentico).

Set up an issue tracker. Most likely, you'll use GitHub issues. Take your time to set up labels and milestones.

# Badges
Use badges to make it easy to find basic information about the status of the project.

Pro tip: generate custom badges via https://shields.io/ ![Custom Badge](https://img.shields.io/badge/hellow-world-yellowgreen.svg?style=popout&logo=github)

Examples:
* Continuous Integration
    * [Travis CI](https://docs.travis-ci.com/user/status-images/) ![Travis](https://travis-ci.org/travis-ci/travis-web.svg?branch=master)
    * [App Veyor](https://www.appveyor.com/docs/status-badges/) ![AppVeyor](https://ci.appveyor.com/api/projects/status/32r7s2skrgm9ubva?svg=true)
* Test coverage
    * [Code Climate](https://codeclimate.com/github/codeclimate/codeclimate/badges) ![Code Climate Coverage](https://api.codeclimate.com/v1/badges/a99a88d28ad37a79dbf6/test_coverage)
* Static code analysis result
    * [Code Climate](https://codeclimate.com/github/codeclimate/codeclimate/badges) ![Code Climate](https://api.codeclimate.com/v1/badges/a99a88d28ad37a79dbf6/maintainability)
    * [SonarCloud](https://sonarcloud.io/documentation/user-guide/project-page/)
* Deployment/Package status
    * [Netlify](https://www.netlify.com/blog/2019/01/29/sharing-the-love-with-netlify-deployment-badges/)
    * [npm](https://docs.npmjs.com/)
    * [nuget](https://docs.microsoft.com/en-us/nuget/)
* Chat
    * [Stack Overflow](https://stackoverflow.com/) [![Stack Overflow](https://img.shields.io/badge/Stack%20Overflow-ASK%20NOW-FE7A16.svg?logo=stackoverflow&logoColor=white)](https://stackoverflow.com/tags/kentico-cloud)

# Google Analytics
Add [Google Analytics Beacon](https://github.com/Kentico/google-analytics-beacon-net) service to the bottom of README. The format is the following:

`![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-[account property ID]/[relative page path]?pixel)`

Example:

`![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/delivery-sdk-net/wiki/Home?pixel)`

# Tests
- _❔ Optional, but highly recommended._

Include at least a basic set of (unit) tests.

# Review
- Ask your colleagues to do a code review, basic testing and proofreading before you publish any project. The [community team](mailto:developerscommunity@kentico.com) may also help.

# Continuous Integration
- _❔ Optional, but highly recommended._

Setting up CI, makes it easy for contributors to know whether their code works as expected.

- Set up a build agent (AppVeyor, Travis, etc.)
  - Make it run tests
  - Fail builds on failed tests
- Set up [status checks](https://help.github.com/articles/about-required-status-checks/) via web hooks

# Protect the master branch
![Status checks](https://i.imgur.com/pcb3IF7.png)

# Add collaborating teams
- _🔒 Required for private repositories too_
![Collaborators](https://i.imgur.com/0qkbWe1.png)
>In most cases, it'll be `Admin` permission for Developer Community team and `Write` permission for Employees team.

# Releases
- Create an initial release
- **Always** follow [Semantic Versioning](http://semver.org/)

# Want to make the repo even more friendly?
- Read the [Pre-launch checklist](https://opensource.guide/starting-a-project/#your-pre-launch-checklist).

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/Home/wiki/Checklist-for-publishing-a-new-OS-project?pixel)

