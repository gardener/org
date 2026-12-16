# GitHub Organization Owners

On GitHub, [organization owners](https://docs.github.com/en/organizations/managing-peoples-access-to-your-organization-with-roles/roles-in-an-organization#organization-owners) have complete administrative access to the organization.
This includes full control over all repositories of the organization.

The Gardener project strives to have the least amount of organization owners possible.
However, a minimum of 3 owners has to be kept while ensuring to provide decent support for the areas of responsibility.

In a few cases, the owning enterprise of a GitHub organization may govern configuration that organization owners cannot control.
The [Gardener](https://github.com/gardener) organization is governed by the [NeoNephos Foundation](https://github.com/neonephos) enterprise.

## Responsibilities

There are different areas of responsibilities that organization owners have to take care of.
At least 1 owner has to be assigned per area while multiple are recommended to split the workload.
Organization owners are expected to react to a task within their area of responsibility within 72 hours.

### CI/CD

* Prow
  * Configuration through [ci-infra](https://github.com/gardener/ci-infra)
  * Operation
* GitHub Actions
  * Reusable workflows
  * Ensuring [secure use](https://docs.github.com/en/actions/reference/security/secure-use) practices
  * Security hardening
* Gardener GitHub Apps (first party)
  * Full lifecycle management
  * Regular review

### Repository Transfers

* Incoming repositories 
  * Adding the new repository to be controlled through the [Peribolos](https://docs.prow.k8s.io/docs/components/cli-tools/peribolos/) configuration in [config/org.yaml](/config/org.yaml)
  * Ensuring the repository contains all necessary files from the [repository template](https://github.com/gardener/.repository-template)
  * Source code must be properly [licensed](https://github.com/gardener/.repository-template/blob/main/LICENSE)
* Outgoing repositories
  * Have to be removed from the [Peribolos](https://docs.prow.k8s.io/docs/components/cli-tools/peribolos/) configuration in [config/org.yaml](/config/org.yaml) **before** being transferred
  * Ownership of the repo is transferred to the [gardener-attic](https://github.com/gardener-attic) GitHub organization
  * All open issues and PRs are closed
  * All external collaborators are removed
  * All webhooks, apps, integrations or services are removed
  * GitHub Pages are disabled
  * Remove all teams associated with the repository
  * The repository is marked as archived using GitHub's archive feature

> [!NOTE]
> If a repository: has only the initial commit, holds the content of the repository template, has no further activity, and is no longer required, then it may be deleted.

### Interaction with the NeoNephos Foundation

Sometimes, [owners from the NeoNephos Foundation](https://github.com/orgs/neonephos/people?query=role%3Aowner) may reach out and required collaboration from the Gardener organization owners.
There can also be initiatives that are carried out by the NeoNephos Foundation that organization owners have to react to.

### GitHub Apps (third party)

Next to the GitHub Apps that the Gardener project manages there are also third-party installations of GitHub Apps.
The tasks below are for third-party apps that are installed from outside the Gardener GitHub organization.

* Handling requests for the installation of a new GitHub App
* Keeping track of who requests a GitHub App to be able to follow up on the necessity of an app over time
* Reacting to updated permissions that GitHub Apps request and carefully reviewing them
* Regular review of the inventory of installed GitHub Apps
* Deleting obsolete GitHub Apps

## Nomination

The existing [organization owners](https://github.com/orgs/gardener/people?query=role%3Aowner) nominate a new owner or remove an owner by updating the assignment table in the following section through a pull request.
The proposal is confirmed by [a member of Gardener's technical steering committee (TSC)](https://gardener.cloud/community/steering/#who-is-on-the-technical-steering-committee) by reviewing the pull request.

## Staffing

*Must:*
* At least 3 owners in total
* At least 1 member from the [TSC](https://gardener.cloud/community/steering/#who-is-on-the-technical-steering-committee)
* Not more than 6 owners in total
* All areas of responsibility covered by at least 1 owner
* At least 1 (sub-)area assignment per owner

*Should:*
* Coverage in at least 2 significantly different timezones

## Assignment

| Area of Responsibility                    | Owners                                                                                                              |
|-------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| CI/CD – Prow                                     | [oliver-goetz](https://github.com/oliver-goetz) |
| CI/CD – GitHub Actions                                     | [Michael5601](https://github.com/michael5601) |
| CI/CD – Gardener GitHub Apps (first party)                                     | [Michael5601](https://github.com/michael5601), [oliver-goetz](https://github.com/oliver-goetz) |
| Repository Transfers                      | [marc1404](https://github.com/marc1404)                                                                             |
| Interaction with the NeoNephos Foundation | [marc1404](https://github.com/marc1404), [oliver-goetz](https://github.com/oliver-goetz)       |
| GitHub Apps (third party)                               | _TBD_                                                                                                               |
