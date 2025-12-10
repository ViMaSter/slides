
I don't know how you got into development,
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
  - so, if you'd like, I'd offer a practical guide to

---  
# (a practical guide to)
# Service automation

I have fun playing big companies against themselves:
...one’s own medicine is always the hardest to swallow.
---

Toil SRE book [SRE]
<p>
    <a href="https://sre.google/sre-book/eliminating-toil">Reducing toil (SRE Book)</a>
</p>
<blockquote>
    If a human operator needs to touch your system during normal operations, you have a bug. The definition of normal changes as your systems grow.<br>
    <small>— Carla Geisser, Google SRE</small>
</blockquote>

---

Questionaire:
- Who here writes software?
- Who has heard of Infrastructure-as-code?
- Who has written of infrastructure-as-code?
- Who has used Terraform?
- Who has used NixOS?

- Table of contents:
- Explain
    - Docker
    - Git / GitHub / GitHub Actions
    - Terraform

- What do I want
  - 7 latest daily
  - 4 latest weekly
  - 12 latest monthly
  - 1 per year
  backups
- One-click restores
- Automatic version updates
- 

- Keycloak

- Let's
    - deploy this presentation
      - https://github.com/mahn-ke/repos/tree/main/infrastructure -> open `service.tf`
      - change to subdomain
      - open actions tab
      - see that terraform wants to create a repo
      - creates a file
      - collapse section
      - explain why used
    - dump entire directory in it
    - store a backup
    - apply a backup


- Renovate

- Explain NixOS

- Actively used alternatives (mobile apps, web apps, technologies)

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

- # about: GitHub Actions
- Git: Versionized code repositories 
- GitHub: One (of many) providers to offer storing these [github]
- Forgejo: FOSS alternative 
- GitHub Actions [github_actions]
-    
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
      with:
        fetch-depth: 2 

    - name: Set up Node.js ${{ matrix.node }}
      uses: actions/setup-node@v6
      with:
        node-version: ${{ matrix.node }}

    - name: Install dependencies
      run: npm ci

    - name: Run the tests
      run: npm test -- --coverage

    - name: Upload coverage to Codecov
      uses: codecov/codecov-action@v5
      if: ${{ matrix.node }} == 'lts/*'
      with:
          token: ${{ secrets.CODECOV_TOKEN }}
```

- Explain Terraform
    - Declarative programming (instead of imperative)
    - Describe what you want to have, not how you get there
    - see
      - https://github.com/mahn-ke/repos/blob/main/infrastructure/modules/oauth_client/main.tf#L21-L38
      - https://github.com/mahn-ke/repos/blob/main/infrastructure/modules/oauth_client/main.tf#L77-L81


- Explain NixOS


- Hosting this presentation using my repo
    - Add this to repo:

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

- Paperless [paperless]

- klimmbimm / frills
- gameservers allow-list for friends
- game releases ical
- training iceal
- IRC
- Matrix
- hackertours pretix plugin 

- Pretix
- Gamereleases
- IRC
- Matrix