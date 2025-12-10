- I don't know how you got into development,
  - It all starts with a problem...
    - I was 6 and liked games; but without Internet
    - Remember PC magazines? [magazines]
    - They had demos. [0_screenfun] 
    - And I parents with no issues letting me stay indoors way too long [1_problem]
    - And that's how that rabbit hole started

- It all starts with a problem...
  - Who here uses tracking blockers?
  - Who here uses ad blockers?
  - As with anyone in my generation, I have a healthy relationship with YouTube consumption [2_youtube]
  - Yeah, YouTube doesn't like those [3_adblock]
  - What's my main email provider again?
  - Oh right [4_mail]
    - fun when you think about communicating with people with power of attourney/health related issues/government
  - That's why I'm here; to learn about things and have learned incredible things already
  - Digital governance/sovereignity (Datenhoheit/Bestimmung über die Daten) is already a thing at work
  - but now I'm doing it at home too
  - and here I'm "eating your own dogfood"
  - BUILDING things in a fun way is one thing
  - USING things in a fun way is another
  - GitLab has this "DevOps definition: [gitlab]"
  - Let's start at plan, go to monitor"
  - Which is super interesting, unless I'm doing my taxes or wanna check my next doctors appointment
  - I love tinkering, but sometimes things should just work; automatically
  - so, if you'd like, I'd offer...


^ 6 min ^

- title
  # (a practical guide to)
  # Service automation

  I have fun playing big companies against themselves:
  ...one’s own medicine is always the hardest to swallow.

- standing on the shoulders of giants
  Toil SRE book [SRE]
  <p>
      <a href="https://sre.google/sre-book/eliminating-toil">Reducing toil (SRE Book)</a>
  </p>
  <blockquote>
      If a human operator needs to touch your system during normal operations, you have a bug. The definition of normal changes as your systems grow.<br>
      <small>— Carla Geisser, Google SRE</small>
  </blockquote>

  Questionaire:
  - Who here writes software?
  - Who has heard of Infrastructure-as-code?
    - If we imagine, that I either need to plug in a server or go to Hetzner and buy one in my browser, code does this for me
  - Who has written infrastructure-as-code?
  - Who has used Terraform?
  - Who has used NixOS?

- Table of contents:
  - Explain
      - Docker
      - Git / GitHub / GitHub Actions
      - Renovate
      - Terraform

  - Let's
      - deploy this presentation

  - Actively used alternatives (mobile apps, web apps, technologies)
  
  - A few words on Nix(OS)

^ 7 min ^

- Explain Docker using a Dockerfile for this presentation:
  ```Dockerfile
  FROM node:25-alpine

  WORKDIR /app
  COPY ./ /app

  RUN npm ci

  CMD ["npm", "run", "start"]
  ```
  - Effectively a separate PC you reconstruct from nothing
  - One lie: It's not a separate PC, but makes the mental model easy
- Summary: No more "works on my machine"

- Explian Git
  - Git: Versionized code repositories 
  - GitHub: One (of many) providers to offer storing these [github]
  - Forgejo: FOSS alternative 
  - GitHub Actions [github_actions]
  ```yaml
    name: Build and test

    on:
      - push

    jobs:
      build:
        runs-on: ubuntu-latest
        strategy:
          matrix:
            node: ['lts/*', 'latest']

        steps:
        - name: Checkout repository
          uses: actions/checkout@v6

        - name: Set up Node.js ${{ matrix.node }}
          uses: actions/setup-node@v6
          with:
            node-version: ${{ matrix.node }}

        - name: Install dependencies
          run: npm ci

        - name: Build the project
          run: npm run build

        - name: Run the tests
          run: npm test -- --coverage
  ```
- Summary: No more "tests work on my machine"

^ 9 min ^

- Explain Renovate
  ```json
  // renovate.json
  {
    "$schema": "https://docs.renovatebot.com/renovate-schema.json",
    "extends": [
      "config:recommended"
    ]
  }
  ```

  ```sh
  npx renovate
  ```

  Ta-da: Pull Requests
  [Renovate]

  Built-in Support for quite a lot:
  `artifactory, aws-eks-addon, aws-machine-image, aws-rds, azure-bicep-resource, azure-pipelines-tasks, azure-tags, bazel, bitbucket-server-tags, bitbucket-tags, bitrise, buildpacks-registry, cdnjs, clojure, conan, conda, cpan, crate, custom, dart, dart-version, deb, deno, devbox, docker, dotnet-version, endoflife-date, flutter-version, forgejo-releases, forgejo-tags, galaxy, galaxy-collection, git-refs, git-tags, gitea-releases, gitea-tags, github-release-attachments, github-releases, github-runners, github-tags, gitlab-packages, gitlab-releases, gitlab-tags, glasskube-packages, go, golang-version, gradle-version, hackage, helm, hermit, hex, hexpm-bob, java-version, jenkins-plugins, jsr, kubernetes-api, maven, nextcloud, node-version, npm, nuget, orb, packagist, pod, puppet-forge, pypi, python-version, repology, rpm, ruby-version, rubygems, sbt-package, sbt-plugin, terraform-module, terraform-provider, typst, unity3d, unity3d-packages`

  [renovate_details]

  Which is super neat, since we've defined this pipeline earlier...

  If I'm feeling bold:
  [renovate-autoupdate]
- Summary: No more "I can't keep up with updates"

^ 4 min ^

- Explain Terraform
    - Declarative programming (instead of imperative)
    - Describe what you want to have, not how you get there

    - Let's say I want a subdomain imperatively:  
      https://kas.all-inkl.com/schnittstelle/dokumentation/phpdoc/packages/API%20Funktionen.html

    - Let's say I want a subdomain declaratively:
      ```tf
      locals {
        subdomain_label = replace(basename(dirname(path.cwd)), "-", ".")
      }

      resource "allinkl_dns" "subdomain" {
        zone_host   = "mahn.ke"
        record_type = "A"
        record_name = local.subdomain_label
        record_data = "88.99.215.101"
      }
      ```

      - `terraform plan`

      - `terraform apply`

    - In action: https://github.com/mahn-ke/repos/blob/main/infrastructure/modules/subdomain/infrastructure/subdomain.tf#L5-L10
  
    - deliberately break production by changing IP:
      - open actions and see plan and apply
- Summary: 

^ 6 min ^

#### TODO: Timing
- Let's deploy this presentation:
  - https://github.com/mahn-ke/repos/tree/main/infrastructure -> open `service.tf`
  - change to subdomain
  - open actions tab
  - see that terraform wants to create a repo
  - creates a file
  - collapse section
  - explain why used

  - What do I want
  - Ideally after 1 line of code and dumping the existing code...
  - automated backups
    - 7 latest daily
    - 4 latest weekly
    - 12 latest monthly
    - 1 per year
  - one-click restores
  - automatic version updates for non-breaking changes
    - emails if they fail

- A few words on Nix(OS)
  - Explain Nix
    - Imagine Terraform for your apps
    - Show local nix usage
  - Explain NixOS
    - Imagine Terraform for your system; with bootable ISOs
    - Show ISO build of it


- On Alternatives:
- Paperless [paperless]

Pick a list:
List of software replacements:
- Google Photos -> immich [immich]
- Google Drive -> Nextcloud [nextcloud]
- GMail -> all-inkl [mails]
- FitX -> wger [wger]
- TeamViewer -> RustDesk [rustdesk]
- Twitter -> Tiny Tiny RSS [ttrss]

- Statuspage (Atlassian) -> UptimeKuma [uptimekuma]
- Heroku / AWS -> Portainer [portainer]
- Sentry -> glitchtip [glitchtip]
    - Sentry Client Compatible!
- Elasticsearch/Kibana -> Seq [seq]
- Firebase -> gotifier [gotifiger]
- Single Sign-On -> Keycloak [keycloak]

- klimmbimm / frills
- gameservers allow-list for friends
- game releases ical
- training iceal
- IRC
- Matrix
- hackertours pretix plugin
^ 10 min ^

---

the future is you

be the change you want to see