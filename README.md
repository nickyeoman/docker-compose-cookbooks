<div align="center">
  <img src="https://i.4lt.ca/nickyeoman/dccb.png" alt="Nick Yeoman's Docker Compose Cookbook" width="800"/>
</div>

👤 Author: [Nick Yeoman](https://www.nickyeoman.com/).

Docker Compose file collection reference with the intent of running in production.

## Requirements and Support

I'm only one guy, I tested with

| Software            | Version   |
|---------------------|-----------|
| Debian              | 13        |
| Docker Engine       | 29.6.0    |
| Dockhand            | 1.0.32    |

## 🤔 Assumptions

These compose files make a few assumptions:

1. You are running dockhand.
2. You are using Nginx Proxy Manager (although most have redundant port access).

## 📚 Workflow

The intended workflow is as follows:

1. Add the repository ```https://github.com/nickyeoman/docker-compose-cookbooks.git``` to your dockhand Git repositories (in settings)
1. Create the stack in dockhand

## 🛠 Project Directory Structure

Directories ending with _dev contain projects that are still under development or experimental. These are not yet considered production ready.

Directories ending with _notes contain projects that usually don’t require a full Docker Compose file. They may include notes, example commands, or minimal Compose files just to illustrate setup. For example, the handbrake project has a compose-cpu.yaml and a compose-gpu.yaml.

## Test a Stack

To test a stack, clone the repository, navigate to the directory you're interested in, and run it:

```
git pull https://github.com/nickyeoman/docker-compose-cookbooks.git ~/cookbooks
cd ~/cookbooks
mkdir /data
touch /data/test.env
docker compose --env-file sample.env --env-file /data/test.env up -d
docker compose --env-file sample.env --env-file /data/test.env down
```

Multiple --env-file flags are supported and applied in order.

## Preferred Containers

These are projects that are not supported in this repo and the alternative:

1. [Activepieces](https://www.activepieces.com/) - Automation platform for connecting apps and building workflows.  
   *Preferred alternative: [n8n](https://n8n.io/) - workflow automation with a visual editor, supported in this repo as `n8n`.*

1. [Chatwoot](https://www.chatwoot.com/) - Customer support platform with live chat and a shared inbox.  
   *Preferred alternative: opendesk - AI helpdesk with a shared inbox for email and live chat, supported in this repo as `opendesk`.*

1. [Dockge](https://dockge.kuma.pet/) - Simple Docker Compose stack manager with a clean UI for deploying and managing containers.
   *Preferred alternative: Dockhand - lighter-weight and preferred by the user.*

1. [Docusaurus](https://docusaurus.io/) - Static site generator for documentation websites.  
   *Preferred alternative: [Novaconium](https://git.4lt.ca/4lt/novaconium) - PHP framework for building websites, not a stack in this repo.*

1. [Dozzle](https://dozzle.dev/) — Real-time Docker log viewer web UI.  
   *Preferred alternative: Dockhand has built-in log viewing, making Dozzle redundant.*

1. [DumbBudget](https://github.com/DumbWareio/DumbBudget) - Simple budget tracker for income and expenses.  
   *Preferred alternative: [Paisa](https://paisa.fyi/) - personal finance manager built on plain-text [ledger](https://ledger-cli.org/) files, supported in this repo as `paisa`.*

1. [Duplicati](https://duplicati.com/) - Backup tool with a web UI, encryption and scheduling.  
   *Preferred alternative: [rsync](https://rsync.samba.org/) - simple command-line file copying, run directly on the host instead of in a container.*

1. [Etherpad](https://etherpad.org/) - Real-time shared text editor for quick notes and drafts.  
   *Preferred alternatives: [Docmost](https://docmost.com/) for a wiki with organized pages, and [HedgeDoc](https://hedgedoc.org/) for quick shared Markdown notes, supported in this repo as `docmost` and `hedgedoc`.*

1. [Firefly III](https://www.firefly-iii.org/) - Personal finance manager with budgets, bills and bank imports.  
   *Preferred alternative: [Paisa](https://paisa.fyi/) - personal finance manager built on plain-text [ledger](https://ledger-cli.org/) files, supported in this repo as `paisa`.*

1. [Glance](https://github.com/glanceapp/glance) - Dashboard with feeds, weather, bookmarks and service status.  
   *Preferred alternative: [Novaconium](https://git.4lt.ca/4lt/novaconium) - PHP framework for building websites, not a stack in this repo.*

1. [Gotify](https://gotify.net/) - Self-hosted push notification server for sending messages to apps.  
   *Preferred alternative: [ntfy](https://ntfy.sh/) - simpler pub/sub notification system with mobile and CLI support.*

1. [Harbor](https://goharbor.io/) - Container image registry with scanning, replication and access control.  
   *Preferred alternative: [Gitea](https://about.gitea.com/) - has a built-in container registry next to your code, supported in this repo as `gitea`. Scan images with [Trivy in Gitea Actions](gitea/docs/trivy-actions.md).*

1. [Heimdall](https://heimdall.site/) - Dashboard for organizing links to your apps.  
   *Preferred alternative: [Novaconium](https://git.4lt.ca/4lt/novaconium) - PHP framework for building websites, not a stack in this repo.*

1. [Homepage](https://gethomepage.dev/) - Dashboard with live widgets for your apps and containers.  
   *Preferred alternative: [Novaconium](https://git.4lt.ca/4lt/novaconium) - PHP framework for building websites, not a stack in this repo.*

1. [ITFlow](https://itflow.org/) - IT documentation, ticketing and billing for managed service providers.  
   *Preferred alternative: opendesk - AI helpdesk with a shared inbox for email and live chat, supported in this repo as `opendesk`.*

1. [LinkWarden](https://linkwarden.app/) — Bookmark manager for saving and organizing web links.  
   *Preferred alternative: [Wallabag](https://wallabag.org/) — read-it-later tool for saving articles and offline reading.*

1. [Mail Archiver](https://github.com/s1t5/mail-archiver) - Searchable archive of your mailboxes.  
   *Preferred alternative: [Paperless-ngx](https://docs.paperless-ngx.com/) - document archive that can also import email, supported in this repo as `paperless`.*

1. [MailHog](https://github.com/mailhog/MailHog) - Catches test email from apps, no longer maintained.  
   *Preferred alternative: [Mailpit](https://mailpit.axllent.org/) - maintained replacement that uses the same ports, supported in this repo as `mailpit`.*

1. [NocoDB](https://nocodb.com/) - Spreadsheet-style database, like Airtable.  
   *Preferred alternative: [Novaconium](https://git.4lt.ca/4lt/novaconium) - PHP framework for building websites, not a stack in this repo.*

1. [Open Archiver](https://github.com/LogicLabs-OU/OpenArchiver) - Email archive with full-text search.  
   *Preferred alternative: [Paperless-ngx](https://docs.paperless-ngx.com/) - document archive that can also import email, supported in this repo as `paperless`.*

1. [Outline](https://www.getoutline.com/) - Team wiki and knowledge base.  
   *Preferred alternative: [Docmost](https://docmost.com/) - wiki with organized pages and real-time editing, supported in this repo as `docmost`.*

1. [Portainer](https://www.portainer.io/) - Popular Docker management platform with UI, role-based access, and orchestration features.  
   *Preferred alternative: Dockhand (not linked) - lighter-weight and preferred by the user.*

1. [Passbolt](https://www.passbolt.com/) - Self-hosted password manager built for team collaboration and sharing.  
   *Preferred alternative: [Vaultwarden](https://github.com/dani-garcia/vaultwarden) - lightweight Bitwarden-compatible server, supported in this repo as `vaultwarden`.*

1. [PeerTube](https://joinpeertube.org/) - Self-hosted video sharing, like YouTube.  
   *Preferred alternative: [Immich](https://immich.app/) - photo and video library with a mobile app, supported in this repo as `immich`.*

1. [Piwigo](https://piwigo.org/) - Self-hosted photo gallery and management software.  
   *Preferred alternative: [Immich](https://immich.app/) - modern photo and video management with mobile app, ML-powered search, and face recognition.*

1. [Upscayl](https://upscayl.org/) — AI image upscaling tool for enhancing image resolution.  
   *Preferred alternative: [InvokeAI](https://invoke-ai.github.io/) - full generative AI suite with upscaling and image generation workflows.*

1. [Uptime Kuma](https://uptime.kuma.pet/) - Self-hosted monitoring tool for uptime and service checks.  
   *Preferred alternative: [Gatus](https://github.com/TwinProduction/gatus) - code-based health/status dashboard with GitOps-style configuration.*

1. [Zammad](https://zammad.org/) - Helpdesk and ticketing system.  
   *Preferred alternative: opendesk - AI helpdesk with a shared inbox for email and live chat, supported in this repo as `opendesk`.*



## Similar Projects

* [Awesome Compose](https://github.com/docker/awesome-compose/) -  A starting point for integrating different services using a Compose file.
* [Docker compose collection](https://github.com/PAPAMICA/docker-compose-collection) Deploy multiple services easily and quickly.
* [Funky Penguin's Geek Cookbook](https://geek-cookbook.funkypenguin.co.nz/)
* [hotio.dev](https://hotio.dev/) - These are images not compose files, but very useful. 
