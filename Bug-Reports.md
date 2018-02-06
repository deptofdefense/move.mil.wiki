Help us improve the quality of Move.mil!

If you have a bug to report, a correction to provide, a suggestion to make, or a question to ask, let us know!. Anyone with a GitHub account can create [a new issue](https://github.com/deptofdefense/move.mil/issues/new) or comment on [existing issues](https://github.com/deptofdefense/move.mil/issues). Help us avoid duplicate issues by looking through the existing issues before reporting a new issue.

If you're new to GitHub, you may find the following tutorials helpful:

- [About issues](https://help.github.com/articles/about-issues/)
- [Creating an issue](https://help.github.com/articles/creating-an-issue/)
- [File attachments on issues and pull requests](https://help.github.com/articles/file-attachments-on-issues-and-pull-requests/)

Issues (and pull requests and documents and wikis) on GitHub use a text format known as Markdown. GitHub has several pages that explain this lightweight text formatting language:

- [About writing and formatting on GitHub](https://help.github.com/articles/about-writing-and-formatting-on-github/)
- [Basic writing and formatting syntax](https://help.github.com/articles/basic-writing-and-formatting-syntax/)

## Addressing and Resolving Bug Reports

The Move.mil team will make every effort to promptly address bug reports. The process for addressing bug reports looks something like:

1. A new bug report is filed at [github.com/deptofdefense/move.mil/issues](https://github.com/deptofdefense/move.mil/issues).
2. A member of the team will triage the issue and apply relevant [labels](https://github.com/deptofdefense/move.mil/labels). If necessary, a member of the team will pose refining questions to the reporter of the issue on the issue's page.
3. Once all questions on the report have been answered, the issue will be labelled "up for grabs." At this point, a member of the Move.mil team (be it a designer or developer) will add the issue to their queue.
4. The Move.mil team member working on the issue will remove the "up for grabs" label and add the "in progress" label.
5. Once the issue has been addressed (and a pull request has been merged), the issue will be closed (preferably [automatically via commit messages](https://github.com/blog/1386-closing-issues-via-commit-messages)).

As part of the deploy process, code merged to the master branch will be automatically deployed to a staging environment. The now-closed issue will make its way through the standard process of merging code to the production branch and deploying to the production environment. Therefore, there may be a slight delay between the time when an issue is closed on GitHub and when the fix appears on the website.