# **Flow**
**TODO**
* [ ] Add a diagram for the overall workflow

# **Merge Requests** 

Any change related to CHP repositories is done with a **merge**(pull) **request**! Each merge request follows the [branching pattern](#creating-branches). 

#### Assignment
- **optimally** to be assigned to a developer who have no contribution to the merge request

#### Bug Fixes/Patches 
1. Must be first done on the main **`master`** branch to prevent unexpected bugs in next releases
2. Then should be *cherry-picked** to a [release (maintenance) branch](#maintenance-and-releases) (e.g. **`release-2.0`**)

**cherry-pick* is a git feature to apply the changes introduced by an existing commit(s) usually to a branch. The feature is available in merge requests (after merge) and commit details on [Gitlab](https://docs.gitlab.com/ee/user/project/merge_requests/cherry_pick_changes.html).

# **Versioning**

https://semver.org/


# **Creating branches**
For a merge request, each branch is branched off the latest `master` or `release-x.x`.
### `<type>/<name>`

#### `<type>`
```
feature  - New feature
fix      - Fix issues of the codebase
chores   - Project setup, tool changes and configuration
refactor - Code refactoring
test     - Additional tests
build    - Build system or external dependencies (e.g. Docker, NPM and Nodejs)
docs     - Documentation only changes
```

#### `<name>`
Always use **lowercase** letters, underscores to separate words and keep it short.

#### Examples
```
feature/create_patient
feature/register_treatment
fix/register_treatment
fix/error_handling
build/upgrade_packagelock
build/optimize_image
chores/ci_integration
refactor/create_patient
test/register_treatment
```

# **Committing code**

#### What a good commit is like
- Specific - being generic makes the commit history hard to follow. Some message smells start like *Update*, *Edit* and so on
- Atomic - singular;  check if the change covers only a single scope and thus reversible
- Searchable 
- Intentional - tell why the change is helpful if applicable

#### Commit message (:warning: **Deprecated** -> Refer to [conventional commit](#conventional-commits-draft))
*  Always use Present Tense in your commit messages and should include only one verb, like:

```shell
git commit -m "Add x feature for y intention"
git commit -m "Fix x issue to do y"
git commit -m "Refactor x method for y"
```
*  The commit message should describe the change you have made

**Not recommended:** ~~`git commit -m "refactor x method and fix y issue"`~~



#### Commit content (code):

Like your commit message, your commit should include one piece of functionality at a time. Keep it as small as possible.

# Maintenance and releases

This section explains the maintenance and release strategy used by applications/services and modules.

## Branches

In addition to the `master` branch and feature branches which are used during development, it is also required to have
release/maintenance branches which are used to apply bug fixes to previously released versions of the application.

`master` --> `release-x.x` where `x.x` is the major and minor version of the release, e.g. `release-2.0`, `release-2.1`, `release-3.0`, etc. 
Most of the time the release branch will be created from the master branch but it is also possible to create it from a tag later on.

## Tags

In contrary to branches where further code changes can be applied, a tag represents a fixed state of the application at a certain point in time
based on a specific commit. Tags are used to create a new release of the application with a specific version.

`master` --> `vx.x.x` where `x.x.x` is the major, minor and patch version of the release, e.g. `v2.0.0`, `v2.1.0`, `v3.0.0`, `v3.12.1`, etc.
Similar to branches, tags are created from `master` most of the time, unless a hotfix was applied to a release branch, then the tag would be created
from that branch, e.g. `release-2.0` --> `v2.0.1`

**Note:** Tags always specify the exact version whereas branches omit the patch version.

## Commands

Useful commands to create branches and tags from the command line.

**Note:** It is also possible to do most of the tasks through the GitLab UI.

### Create new branch from `master` branch

```sh
git checkout master
git pull
git checkout -b <branch_name>
git push -u origin <branch_name>
```

### Create new branch from existing tag

```sh
git checkout -b <branch_name> <tag_name>
git push -u origin <branch_name>
```

### Create new branch from previous commit

```sh
git log --pretty=oneline
git checkout -b <branch_name> <commit_sha>
git push -u origin <branch_name>
```

### Create new tag from `master` branch

```sh
git checkout master
git pull
git tag -a <tag_name> -m <tag_message>
git push origin <tag_name>
```

### Create new tag from previous commit

```sh
git log --pretty=oneline
git tag -a <tag_name> -m <tag_message> <commit_sha>
git push origin <tag_name>
```

## Examples

Projects using the described maintenance and release strategy.

- [camelot-auth](https://gitlab1.camelot-idpro.de/camelot-cloud-platform/camelot-auth)
- [kubernetes](https://github.com/kubernetes/kubernetes)
- [vscode](https://github.com/microsoft/vscode)

# New major releases

*Draft*

This section explains the development and release process for new major releases of
Hypertrust Platform services and modules.

**Note:** Modules which do not implement any platform specific functionality do
not need to follow the described release process in this section.

## Concept

All Hypertrust Platform services and some modules on the same major version need
to be compatible to guarantee stability for external users and to allow them to
update to a new minor version of a component without worrying about breaking changes.
Therefore, changes which break the compatibility between components need to
be included in a new major release of the platform.

When a new major platform release is done, it is required to bump the major version of
all services and modules even if no breaking changes or any changes at all were done.
This also means that all breaking changes which are planned for a component need to
be ready for the release, it is not possible to add breaking changes later on for the current release.

There is no fixed time interval of when a new major platform release will be done. The decision of when
to do a new major release will be based on the requirement of different components to introduce
breaking changes.

In the following sections the branching and release/tag strategy will be described.

## Branches

In order to work on new breaking changes without disrupting development of the current release
a new branch called `next` needs to be created for each component. The branch will be initially
created from `master` and all changes which should only be included in the new major release need to be
added to this branch. The development process follows the same approach as described [above](#merge-requests).
To keep the `next` branch up-to-date with new changes in the `master` branch it will be required to
periodically rebase the `next` branch against `master`. In some cases it might also be required to cherry-pick
individual changes from `master`.

The `next` branch will be merged into master once the major platform release is done and will be discontinued
until it is required to work on changes for new major release at which point it would again be recreated from `master`.

## Tags

**Note:** This section does not apply if you are using semantic release to automate your releases as it creates the tags automatically based
on the release channel, e.g. if the branch is called `next` it will automatically use the `-next.x` suffix.

During development on the `next` branch all versioned releases are considered pre-releases. This means when creating
a new tag on the `next` branch it needs to be suffixed with `-alpha.x`, `-beta.x` or `-rc.x` where `x` will be incremented for each
pre-release, e.g. `v4.0.0-alpha.0`, `v4.0.0-alpha.1`, `v4.0.0-alpha.2` etc.

## Conventional Commits **(*Draft*)**

For consistent (and potentially more readable and informative) commits across repositories, conventional commit format is used. This allows in turn automation in release processes.The convention has the following the pattern:

**`type(scope?): subject`**

```sh
feat(file): upload File through REST API
fix: use plural for enum file name 'application-groups' for consistency
chore: reuse 'q-gate-report' job of 'ci-cd' repo
```

- **Type**: Describes the category of your change. Commonly used: 
    - `feat` - a new feature/**behaviour** 
    - `fix` - a bug fix (to an existing behaviour) 
      <br/>
      > :notebook: **Note**: There is one addition in our team where it is used for production dependency updates - *patches*

    - `refactor` - *structure only* - code behaviour does not change
    - `chore` - development (productivity) related change, e.g. CI/CD or development dependencies
    - `docs`
    - `test`
- **Scope**
  - Describes the module affected by your change
  - Highly project specific, e.g. changed package in Mono-Repo, component in component library, etc.
- **Subject**
  - Terse description
  - Avoid repeating information from type and scope
  - Describe what the component does after your change 

>:information_source: You can use [commitizen](https://github.com/commitizen/cz-cli) to assist you with creating commits that follow the conventional commit convention.

### Automation in release steps 
*Copied from `semnatic-release` docs for convenience*

| Step              | Description                                                                                                                     |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------- |
| Verify Conditions | Verify all the conditions to proceed with the release.                                                                          |
| Get last release  | Obtain the commit corresponding to the last release by analyzing [Git tags](https://git-scm.com/book/en/v2/Git-Basics-Tagging). |
| Analyze commits   | Determine the type of release based on the commits added since the last release.                                                |
| Verify release    | Verify the release conformity.                                                                                                  |
| Generate notes    | Generate release notes for the commits added since the last release.                                                            |
| Create Git tag    | Create a Git tag corresponding to the new release version.                                                                      |
| Prepare           | Prepare the release.                                                                                                            |
| Publish           | Publish the release.                                                                                                            |
| Notify            | Notify of new releases or errors.                                                                                               |

For further details check the following:
- [conventional commit spec](https://www.conventionalcommits.org/)
- [semantic-release](https://semantic-release.gitbook.io/semantic-release/#highlights)
- Examples
  -  [core module](https://gitlab1.camelot-idpro.de/camelot-cloud-platform/camelot-mod-core/-/commits/master)
  -  [document manager service](https://gitlab1.camelot-idpro.de/camelot-cloud-platform/document-manager/-/commits/alpha)