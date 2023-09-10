Welcome to the Auto-GPT project(s)! We appreciate your interest in contributing.
This guide is intended to help (aspiring) contributors find their way, and to increase
the net value of individual contributions.

## For your consideration
This Contribution Guide is not just about writing code. We value and appreciate help in various areas. Here are some ways you can contribute:

* **Documentation**: Writing and maintaining user & developer documentation is crucial for the usability and accessibility of our projects.
* **Research**: Researching new technologies and architectures, and figuring out how to leverage them in our projects keeps us innovative and competitive.
* **Issue Management**: Filtering, improving, and prioritizing issues and pull requests helps us maintain focus on important tasks.
* **Community Support**: Helping out fellow community members fosters a positive and collaborative environment.

While code contributions are what drive the project forward most immediately, the above items are equally important to ensure long-term viability and user/developer adoption. We appreciate your efforts in any of these areas!

### Code of Conduct
We expect any contributor to adhere to our [Code of Conduct](https://docs.agpt.co/code-of-conduct/). This way, we maintain a respectful and productive environment. Please familiarize yourself with the CoC if you're unsure what is considered appropriate behavior.

### Related Links 🔗
* [**📜 Auto-GPT Roadmap**](https://github.com/orgs/Significant-Gravitas/projects/2):
    here we keep track of the bigger picture in terms of development goals.
* [**🧮 Auto-GPT Project Board**](https://github.com/orgs/Significant-Gravitas/projects/1):
    serves as our collective to-do list and an overview of ongoing work.
* [**🤖 Auto-GPT dev channel on Discord**][dev channel]:
    the place to be if you want to get in touch with maintainers or fellow contributors.

[dev channel]: https://discord.com/channels/1092243196446249134/1095817829405704305

## Lots of ways to contribute 🚀
1. [Managing issues and PRs 🕵🏼](#managing-issues-and-prs-)
   - [Level 1: no permissions needed](#level-1-no-permissions-needed)
   - [Level 2: Catalyst 🦸🏼](#level-2-catalyst-)
2. [Community Support 🧑🏼‍🚒](#community-support-)
3. [Contributing Code 🧑🏼‍💻](#contributing-code-)
   - [House rules](#house-rules)
   - [Pre-development Checklist for non-small changes](#pre-development-checklist-for-non-small-changes)
   - [Code guidelines](#code-guidelines)
   - [Prompts, Performance & Benchmarking](#prompts-performance--benchmarking)
4. [Contributing Documentation 📖](#contributing-documentation-)
5. [Creating benchmarking challenges 📊](#creating-benchmarking-challenges-)
6. [Other ways to contribute 🫱🏼‍🫲🏼](#other-ways-to-contribute-)
   - [Hunting & Reporting Bugs](#hunting--reporting-bugs)
   - [Suggesting Enhancements](#suggesting-enhancements)


## Managing issues and PRs 🕵🏼
You can help us a lot to manage our workload for processing contributions by filtering, improving, and prioritizing issues and pull requests. At scale, this is the most time-consuming part of work on OSS projects.

*The better contributions are organized, the greater their value.*

### Level 1: no permissions needed
You can already do a lot without having any extra permissions:
* **Upvote** important issues and PRs
* **Downvote** duplicate or low-quality issues and bad PRs

* **Review PRs,** checking them for code quality and usefulness
* **Help issue/PR authors** to ensure their contribution has all the necessary information
* **Find PRs that have the same goal,** and advise the authors to work together or review each others work

* **Flag high-value PRs** that can easily be merged or integrated to a Maintainer
* **Compile a list of important issues and/or PRs,** and work with a Catalyst/Maintainer to prioritize them
* **Compile a list of duplicate or related issues,** and work with a Catalyst/Maintainer to clean them up or consolidate them

* **Test PRs** that are labeled as [`needs manual testing`](https://github.com/Significant-Gravitas/Auto-GPT/pulls?q=is%3Apr+is%3Aopen+sort%3Areactions-%2B1-desc+label%3A%22needs+manual+testing%22)

**If you contribute significantly at this level, we'd love to make you a Catalyst! 🚀
To be considered, DM a Maintainer a list of 20 links to contributions of yours.**

### Level 2: Catalyst 🦸🏼
As a Catalyst, you can label and/or close issues and pull requests. We really appreciate
it if you help us out with this. It makes sense to combine this with a
_Community Support Lite_ kind of role, as you'll have a good view of existing issues.

For further info on how to _Catalyze_, see the [Catalyst guide](./Catalyzing.md).


## Community Support 🧑🏼‍🚒
Become an active member of our community by helping out fellow community members! This can involve answering questions, providing guidance, or sharing your expertise and insights. Your support helps foster a positive and collaborative environment. 💖

People will ask for help in various places:
- The [Auto-GPT Discord guild](https://discord.gg/autogpt)
- [GitHub Discussions](https://github.com/Significant-Gravitas/Auto-GPT/discussions)
- [/r/AutoGPT](https://www.reddit.com/r/AutoGPT/)

**If you are very active and helpful, you will be noticed by our support crew, and they
can give you an official Support badge! 🚀**


## Contributing Code 🧑🏼‍💻
If you're ready to contribute code, do what you do best! Meanwhile, also make sure to adhere to our code guidelines and thoroughly test your changes before submitting them for review.

### House rules
1. Maintainers have limited time. Please be considerate of this.
    * Do not ask them for programming help. They are busy enough debugging their own code. ;-)
    * Please don't make more non-trivial changes than needed. This makes PRs harder to review.
2. Pull requests must have a description stating *what* they change and *why*, or they will not be looked at.
3. Big, complicated, or architectural changes should be checked with a Maintainer *first*. Just ping them with your idea in the [dev channel], or make sure it is in line with a roadmapped/approved issue or proposal.
   See also our [roadmap] and [project board].
4. If you are working on a PR related to a GitHub issue, _please state so!_ to protect yourself and others from doing duplicate work.

[dev channel]: https://discord.com/channels/1092243196446249134/1095817829405704305
[roadmap]: https://github.com/orgs/Significant-Gravitas/projects/2
[project board]: https://github.com/orgs/Significant-Gravitas/projects/1

### Pre-development Checklist for non-small changes
- [ ] Find the GitHub issue you want to address
  - [ ] If none exists, create an issue or draft PR and ask a Maintainer for a check
- [ ] Check for related, similar, or duplicate pull requests
- [ ] Create a draft pull request
  - [ ] Complete the PR template for the description
  - [ ] Link any GitHub issue(s) that are resolved by your PR

### Code guidelines

#### Formatting
We maintain a consistent coding style using `black` and `isort`. Before submitting code changes, format your code by running:

```bash
black .
isort .
```

Set up pre-commit hooks to automate code formatting and checks before each commit:

1. Install the `pre-commit` package with `pip install --user pre-commit`.
2. Run `pre-commit install` in the project's root directory.

> ⚠️ Formatting changes based on personal preference aren't always appreciated, so try to refrain from that.

#### Test coverage
If you are adding new functionality, make sure it is covered by tests &ndash; preferably
integration tests.
When writing new tests, do this using `pytest` rather than `unittest`-style.
For instructions on running tests, see [Running tests](https://docs.agpt.co/testing/).

For tests involving calls to the OpenAI API, we use `VCRpy` to cache requests and responses in cassettes. When modifying prompts, update the cassettes accordingly.

- No prompt change: No API tokens are consumed.
- Prompt change without a matching cached request: Add an API key to `.env`, and the tests will make a real API call.

In our CI pipeline, Pytest uses cassettes, and an API key is only available for CI runs
on branches in the main repo.
<!-- TODO: fix CI with prompt changes for forks -->

#### Refactoring
Refactoring is not a problem, as long as it stays within the scope of the changes that form the core of your PR.

### Prompts, Performance & Benchmarking
There are no silver bullets or absolute optima when it comes to prompt engineering.
LLMs are like black boxes, and will remain as such for the foreseeable future.

Some advice:
* Check out OpenAI's [GPT best practices] guide
* Use `agbenchmark` to evaluate the performance impact of your changes

When your changes result in a prompting change, you must run the benchmark with `agbenchmark start --maintain` to make sure your changes don't regress Auto-GPT's performance in any measurable way.

[GPT best practices]: https://platform.openai.com/docs/guides/gpt-best-practices


## Contributing documentation 📖
We have documentation in various places:
- User docs and basic developer docs at [docs.agpt.co](https://docs.agpt.co)
- Internal & contributor docs in our [Nexus (knowledge base)](https://github.com/Significant-Gravitas/Nexus/wiki)
- README.md and CONTRIBUTING.md in the [Auto-GPT repo](https://github.com/Significant-Gravitas/Auto-GPT)

These docs should all work together to guide anyone interested in using or contributing to Auto-GPT. Writing good docs and maintaining them isn't easy though, and it is often forgotten when building new features, so heroes who want to contribute to our docs are very welcome! You can:
- **Edit documentation**: Review and enhance existing documentation for clarity and accuracy.
- **Create new docs**: If you identify gaps or missing information, consider adding new documentation to address these areas.


## Creating benchmarking challenges 📊
There are two reasons to add interesting new challenges to the benchmark:
* If Auto-GPT can't do it yet, that gives us something to work towards
* If Auto-GPT can already do it, it may increase our ranking w.r.t. competitors

Feel free to pitch your idea in the [#benchmarks] channel, or if you feel confident, submit a PR to the [Auto-GPT-Benchmarks repo] directly!

[#benchmarks]: https://discord.com/channels/1092243196446249134/1097875855214137374
[Auto-GPT-Benchmarks repo]: https://github.com/Significant-Gravitas/Auto-GPT-Benchmarks


## Other Ways to Contribute 🫱🏼‍🫲🏼
There are many other ways to contribute to our project. Consider reporting bugs, suggesting enhancements, or just engaging with our community. Every contribution, no matter how small, helps us improve Auto-GPT. :-)

### Hunting & Reporting Bugs
If you encounter a bug in the project, you can contribute by reporting it. Here's how:

1. **Avoid duplicates**: Search for an existing GitHub issue that describes the same problem or idea.
2. **GitHub Issue**: If no such issue exists yet, create one with a clear description and title.
3. **Problem Description**: Provide a step-by-step description of how to reproduce the bug.
4. **Supporting Information**: Include relevant logs, screenshots, or additional details that can help in debugging.

### Suggesting Enhancements
If you have ideas for new features or improvements, you can contribute by suggesting enhancements:

1. **Check the project board**: Make sure your idea is not on the [project board] yet.
2. **Ask**: Pitch your idea in the [dev channel] to make sure there is no immediate issue with it.
3. **GitHub Issue**: Open a GitHub issue with a clear and descriptive feature request title.
4. **Detailed Description**: Provide a comprehensive description of the proposed enhancement, including its benefits and potential drawbacks.
5. **Examples and Mockups**: If applicable, offer examples or mockups to illustrate your idea.
