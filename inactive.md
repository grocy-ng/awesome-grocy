# Inactive Grocy Projects

Archived, deprecated and stale projects, kept for reference and as starting points. See the [main list](readme.md) for maintained ones.

## Contents

- [Forks and Alternative Servers](#forks-and-alternative-servers)
- [Android](#android)
- [iOS](#ios)
- [Web and Desktop Frontends](#web-and-desktop-frontends)
- [Barcode Scanning](#barcode-scanning)
- [Hardware](#hardware)
- [Label Printing](#label-printing)
- [Home Assistant Integrations](#home-assistant-integrations)
- [Home Assistant Cards](#home-assistant-cards)
- [Home Assistant Add-ons](#home-assistant-add-ons)
- [Automation](#automation)
- [Voice and Chat Bots](#voice-and-chat-bots)
- [AI and MCP](#ai-and-mcp)
- [Recipes and Meal Planning](#recipes-and-meal-planning)
- [Receipts, Stores and Data Imports](#receipts-stores-and-data-imports)
- [Libraries](#libraries)
- [Tools and Sync](#tools-and-sync)
- [Deployment](#deployment)
- [Other](#other)

## Forks and Alternative Servers

- [grocy blocked locations fork](https://github.com/fraklein/grocy) - Fork that can exclude a location from quick consumption.
- [grocy Kroger receipt fork](https://github.com/zebfross/grocy) - Fork that imports Kroger receipt data into stock.
- [grocy meal usage fork](https://github.com/Revanas/grocy) - Fork that adds a report of product use in the meal plan.
- [grocy multi-instance fork](https://github.com/fgrsnau/grocy) - Fork that runs several instances from one install through a configurable data path.
- [grocy permissions fork](https://github.com/WWU-IfAS/grocy) - Fork that hides unused features and tightens default permissions.
- [grocy-diabetes](https://github.com/htpcent/grocy-diabetes) - Fork that adds nutritional values and product information for diabetes.
- [grocybag](https://github.com/ifpthenq/grocybag) - Fork of Grocy that claims added features, which its README does not list.
- [not-grocy-server](https://github.com/mohe2015/not-grocy-server) - Experimental Rust backend for the not-grocy fork.
- [not-grocy](https://github.com/hackathi/not-grocy) - Archived fork of Grocy from 2021, with public demos never set up.

## Android

- [Grocy Android ML Kit unlock](https://github.com/patzly/grocy-android-unlock) - Unlock key for the ML Kit scanner in Grocy Android.
- [Grocy for Wear OS](https://github.com/aimok04/grocy-for-wear-os) - Unofficial Wear OS app that shows Grocy shopping lists through a phone companion app.
- [Grocy Legacy for Android](https://github.com/patzly/grocy-android) - Grocy Android, no longer developed and replaced by Grocy KMP.
- [grocy-android (byi09)](https://github.com/byi09/grocy) - Android client for Grocy built on its official API, with stock overview and shopping lists.
- [grocy-android label printing fork](https://github.com/wedganw/grocy-android) - App fork that prints labels for purchased stock entries.
- [grocy-android pre-Lollipop fork](https://github.com/jadyndev/grocy-android) - App fork that runs on Android versions older than 5.0.
- [grocy-android S-Kaupat fork](https://github.com/rkantos/grocy-android) - App fork that looks up products from the Finnish S-Kaupat store.
- [grocy_app](https://github.com/Muesombrus/grocy_app) - Flutter mobile client for Grocy, with only the default Flutter starter text in the README.
- [papilan](https://github.com/alinmistode/papilan) - Android client for Grocy with stock overview, offline shopping lists and barcode scanning.

## iOS

- [grocy-ios (German)](https://github.com/supergeorg/grocy-ios) - German-language iOS app for Grocy covering stock entry and purchases, from 2020.
- [Grocy-SwiftUI (pklebba)](https://github.com/pklebba/Grocy-SwiftUI) - SwiftUI client for macOS and iOS.

## Web and Desktop Frontends

- [franz-grocy](https://github.com/hannahswain/franz-grocy) - Franz recipe that loads Grocy as a tab in the Franz messaging app.
- [Grocy Simplified](https://github.com/mariaannagoeschl/grocy-simplified) - Simplified front end for Grocy that shows only everyday features.
- [grocy-experimental-features-client](https://github.com/klupp/grocy-experimental-features-client) - React client for the Grocy Experimental Features service.
- [grocy-mobile](https://github.com/winterscar/grocy-mobile) - Mobile-first client for Grocy, from 2021.
- [grocy-ui](https://github.com/RossMcMillan92/grocy-ui) - Simpler web UI for Grocy, a Next.js project with little documentation.

## Barcode Scanning

- [Barcode Buddy documentation](https://github.com/Forceu/barcodebuddy-documentation) - Documents Barcode Buddy, which sends scanned barcodes to a Grocy server through its API.
- [barcode-reader](https://github.com/mrVanDalo/barcode-reader) - Nix flake that reads USB barcode scanner input from /dev/input and prints each scan.
- [Boomcode barcode plugin](https://gitlab.com/alirezashr/grocy-boomcode-barcode-plugin) - Grocy barcode lookup plugin for GS1 Iran codes.
- [grocy-barcode-plugin](https://github.com/amazingproducer/grocy-barcode-plugin) - Grocy plugin that looks up product names for barcodes on upc.shamacon.us.
- [grocy-barcode](https://github.com/nadiamoe/grocy-barcode) - Daemon that adds or removes Grocy products when a barcode reader scans them.
- [grocy-create-product](https://github.com/andreheuer/grocy-create-product) - Python script that creates Grocy products from scanned barcodes using Open Food Facts data.
- [grocy-headless-client](https://github.com/amazingproducer/grocy-headless-client) - Headless USB barcode scanner client that adds scanned products to Grocy stock.
- [grocy-pyscanner](https://github.com/grocy/grocy-pyscanner) - Python barcode scanning helper, outdated and unmaintained.
- [grocy-scanstation](https://github.com/napomat/grocy-scanstation) - Browser scan station for Grocy, configured through an auth.js file with the server URL and API key.
- [GrocyCompanion (English)](https://github.com/sliveysun/GrocyCompanion) - English-language fork of GrocyCompanionCN for scanning barcodes to consume and restock Grocy items.
- [grocyzebra](https://github.com/dcough/grocyzebra) - Forwards Zebra scanner barcodes to Barcode Buddy, which clears the Grocy shopping list.
- [imagebuddy](https://github.com/JoshGud777/imagebuddy) - Adds product images to Grocy by looking up UPC codes.

## Hardware

- [ESP32 Grocy barcode scanner](https://github.com/XDROLLOXD/ESP32_Grocy_Barcode_Scanner) - ESP32 scanner with a GM60 module for Grocy, with an MQTT interface in version 2.0.
- [ESP32-2432S022 LVGL example](https://github.com/Risto97/ESP32-2432S022_lvgl_example) - Runs a smart fridge app on an ESP32 display that reads and updates Grocy stock through the Grocy HTTP API.
- [Grocy Pad](https://github.com/tjhowse/grocy_pad) - MicroPython shopping list device for ESP32 boards that works with Grocy.
- [grocy-pantryscanner-GTK](https://github.com/dominiczedler/grocy-pantryscanner-GTK) - GTK pantry scanner for Grocy on a Raspberry Pi.
- [grocy_client](https://github.com/jtommi/grocy_client) - Headless Raspberry Pi client that opens a Grocy product if it is closed, or consumes it if it is open.
- [kitchenConsumer](https://github.com/georgegebbett/kitchenConsumer) - Python kitchen-screen app with some Grocy and Barcode Buddy functions, not yet ready for use.

## Label Printing

- [brother_ql_web (Grocy)](https://github.com/koppenho/brother_ql_web) - Web service for printing labels on Brother QL printers, with Grocy label support.
- [johnnieblows/brother_ql_web](https://hub.docker.com/r/johnnieblows/brother_ql_web) - Docker image of a brother_ql_web fork with Grocy API support.
- [Thermopolist](https://gitlab.com/derobert/grocy-label-printer) - Prints Grocy labels on a Brother PT-P910BT printer over Bluetooth.

## Home Assistant Integrations

- [Grocy (archived copy)](https://github.com/kerozoli/grocy) - Archived copy of the Grocy Home Assistant integration.
- [Grocy Home Assistant integration](https://github.com/custom-components/grocy) - Original Home Assistant integration, superseded by the iamkarlson fork.
- [grocy integration (harry-bridge)](https://github.com/harry-bridge/grocy-hacs) - Integration fork with sensors for all products, locations and quantity units.
- [Grocy shopping list (legacy)](https://github.com/smhgit/a8cfe7a8-6bc7-11ea-bc55-0242ac130003) - Legacy Home Assistant integration that adds a Grocy shopping list.
- [grocy-home-assistant](https://github.com/vanHeemstraSystems/grocy-home-assistant) - Notes and configuration for running Grocy with Home Assistant, built on a Lovelace chores card.

## Home Assistant Cards

- [Chores card (GJL91)](https://github.com/GJL91/lovelace-grocy-chores-card) - Chores card fork with a track-all button and extra due date options.
- [Chores card with points](https://github.com/PaulGalm/lovelace-grocy-chores-card-with-points) - Chores card fork that adds points.
- [Grocy chores card](https://github.com/isabellaalstrom/lovelace-grocy-chores-card) - Archived Lovelace card that shows Grocy chores and tasks.
- [Grocy Meals Card](https://github.com/torrancew/lovelace-grocy-meals-card) - Lovelace card that shows the Grocy meal plan on a Home Assistant dashboard.
- [Grocy tasks card (deprecated)](https://github.com/isabellaalstrom/lovelace-grocy-tasks-card) - Deprecated Lovelace card for Grocy tasks, replaced by the chores card.
- [grocy-chores-card (clarinetJWD)](https://github.com/clarinetJWD/lovelace-grocy-chores-card) - Fork of the Lovelace card for Grocy chores and tasks.
- [grocy-chores-card](https://github.com/cmmtchll/lovelace-grocy-card-flexible) - Lovelace card that shows and interacts with Grocy chores and tasks in Home Assistant.

## Home Assistant Add-ons

- [Grocy API wrapper add-on](https://github.com/Timmwardion/hassio_addons_mmg) - Runs a Home Assistant add-on that wraps the Grocy API.

## Automation

- [grocy-chores-notifier](https://github.com/gx1400/grocy-chores-notifier) - Python app that sends Pushover notifications listing Grocy chores due in the next seven days.
- [grocy-notifier](https://github.com/stephen304/grocy-notifier) - Script that sends Grocy chore reminders to a WhatsApp group on a cron schedule, only when chores are due.
- [HA-Nemlig](https://github.com/magnuspihl/HA-Nemlig) - Copies the Grocy shopping list into a Nemlig.com basket and imports Nemlig orders into Grocy.
- [JGH_GrocyAssistant](https://github.com/jgherruzo/JGH_GrocyAssistant) - Node-RED flows that run a Grocy assistant through a Telegram bot.
- [MMM-grocy-contrib](https://github.com/SigristLabs/MMM-grocy-contrib) - MagicMirror module that shows Grocy data on a mirror display.
- [MMM-Grocy-Mealplan](https://github.com/B0neD0ct0r/MMM-Grocy-Mealplan) - Early MagicMirror module that shows the Grocy meal plan for the week.
- [MMM-GrocyLists](https://github.com/JHWelch/MMM-GrocyLists) - Archived MagicMirror module that displays Grocy lists.
- [node-red-contrib-grocy (KiwiKid)](https://github.com/KiwiKid/node-red-contrib-grocy) - Work-in-progress Node-RED nodes for managing Grocy, in beta testing.

## Voice and Chat Bots

- [grocy-skill](https://github.com/fipwmaqzufheoxq92ebc/grocy-skill) - Voice assistant skill with a limited set of features for asking about and changing Grocy stock.
- [Rhasspy Grocy skill](https://github.com/MCHellspawn/hermes-app-grocy) - Rhasspy Hermes app that lets users query and change Grocy by voice.
- [telegram-bot](https://github.com/chevli/telegram-bot) - Telegram bot container that answers requests by calling services such as Grocy and Monica.

## AI and MCP

- [Grocy ingredient mixer](https://github.com/fathermahoney/grocy_openai_ingredient_mixer) - Script that reads Grocy stock and asks ChatGPT for meal ideas, posted to Slack.
- [grocy-mcp (johndoyle)](https://github.com/johndoyle/grocy-mcp-server) - MCP server that gives AI assistants such as Claude access to the Grocy API. Archived.
- [MCP Grocy API](https://github.com/saya6k/mcp-grocy-api) - Archived MCP server that exposes the Grocy API to AI assistants.
- [Mealplan](https://github.com/anishanilkumar/mealplan) - Retired meal planner that checks meals against Grocy stock and books cooked ingredients out of it.

## Recipes and Meal Planning

- [dialated-tree](https://github.com/akiraheid/dialated-tree) - Command line tool that adds recipes and their ingredients to Grocy from files.
- [GrocyToChatGPT](https://github.com/yppdr/GrocyToChatGPT) - Application that generates recipes with ChatGPT from the food in a Grocy stock.
- [recipe2grocy](https://github.com/Lucki/recipe2grocy) - Proof-of-concept tool that imports scraped recipes from a URL or HTML file into Grocy.

## Receipts, Stores and Data Imports

- [Dutch supermarket importer](https://github.com/PaulVerhoeven1/grocy-dutch-supermarket) - Python scripts that fetch product data from Jumbo.com and AH.nl and add it to Grocy.
- [Grocy Picnic](https://github.com/koenieee/Grocy-Picnic) - Python connector that adds Picnic online supermarket orders to Grocy.
- [Grocy Trolley](https://github.com/finn-wa/grocy-trolley) - Text-based tool that imports online shop products into Grocy and sends Grocy shopping lists to online orders.
- [grocy-klimadb-importer](https://github.com/zunin/grocy-klimadb-importer) - Importer for a KlimaDB xlsx spreadsheet, loading its data into Grocy.
- [grocy-picnic-sync](https://github.com/crooy/grocy-picnic-sync) - Early Python tool for syncing products from Picnic into Grocy.
- [grocy-unit-import-script](https://gitlab.com/Erik.Lundstedt/grocy-unit-import-script) - PHP script that imports quantity units into Grocy.
- [GrocyPY](https://github.com/rourke750/GrocyPY) - Python tool for importing online receipts into Grocy, dating from 2019.
- [LidGroSyncer](https://github.com/vorostamas/LidGroSyncer) - Python script that adds starred Lidl receipt items to Grocy, creating missing products.
- [lidl-to-grocy](https://github.com/jarvisquis/lidl-to-grocy) - Python script that adds products from the latest Lidl receipt to Grocy by barcode.
- [LidlToGrocy](https://github.com/salvadorbs/LidlToGrocy) - Command-line tool that adds Lidl receipt items to Grocy and fills product data from Open Food Facts.
- [MercatusScrutor](https://github.com/kjpou1/MercatusScrutor) - Playwright scraper that reads Auchan Drive orders and updates Grocy stock from them.
- [picnic-grocy-bridge](https://github.com/thexyno/picnic-grocy-bridge) - Work-in-progress CLI that pushes a Picnic basket into Grocy.
- [picnic-grocy-scripts](https://github.com/larsverp/picnic-grocy-scripts) - Scripts that map Picnic product IDs to EAN codes for a Picnic-to-Grocy workflow.
- [rewe-to-grocy](https://github.com/fzakfeld/rewe-to-grocy) - Prototype script that scrapes REWE in-store purchases and syncs them to Grocy.

## Libraries

- [@digital-alchemy/grocy](https://www.npmjs.com/package/@digital-alchemy/grocy) - TypeScript API adapters for Grocy in the Digital Alchemy framework.
- [grocy-python-openapi](https://github.com/fipwmaqzufheoxq92ebc/grocy-python-openapi) - Python package for the Grocy API, installed with pip or setup.py.
- [grocy-rs (jglauche)](https://github.com/jglauche/grocy-rs) - Rust interface for Grocy, with no README.
- [GrocyPosh](https://github.com/gen2fish/GrocyPosh) - PowerShell wrapper for the Grocy API.
- [pygrocy (DellanX)](https://github.com/DellanX/pygrocy) - Python client library for the Grocy API that installs with pip.
- [pygrocy (SebRut)](https://github.com/SebRut/pygrocy) - Python API client that its author stopped maintaining.
- [pygrocy-ext](https://pypi.org/project/pygrocy-ext/) - Extended release of the pygrocy client on PyPI.
- [pygrocy2](https://github.com/iamkarlson/pygrocy2) - Archived Python client for Grocy, replaced by grocy-py.
- [pygrocydm](https://github.com/fossabot/pygrocydm) - Python client for managing Grocy data entities such as products, chores and locations.

## Tools and Sync

- [DailyItemRemover-Grocy](https://github.com/paulpaul168/DailyItemRemover-Grocy) - Python script, run by a daily cron job, that removes configured products from a Grocy instance.
- [Grocy OIDC LDAP middleware](https://github.com/Jeremiah-Roise/Grocy-openid-connect-middleware) - Grocy middleware that adds OpenID Connect login with an LDAP user backend.
- [Grocy Telegram Bot](https://github.com/dgarcoe/grocy-telegram-bot) - Telegram bot for Grocy with a working shopping list feature.
- [Grocy to Bring](https://github.com/heig/GrocyToBring) - Copies Grocy's missing products into a Bring! shopping list from a Docker container.
- [grocy-alerts](https://github.com/corbolais/grocy-alerts) - CLI that checks Grocy for products due soon and sends alerts by email through SendGrid or to stdout.
- [grocy-backup](https://github.com/jgoett154/grocy-backup) - Utility that backs up Grocy data to a flat JSON file and restores it through the API.
- [grocy-desktop portable fork](https://github.com/MaskedRPGFan/grocy-desktop-portable) - Fork of the Windows app that keeps its data in a portable folder.
- [grocy-importer](https://github.com/adaschma/grocy-importer) - Todo.txt actions for Grocy chores, with an overview and a journal for each chore.
- [grocy-shopping-list-export](https://github.com/jmoseley/grocy-shopping-list-export) - Exports a Grocy shopping list through a Node script configured with the Grocy URL and API key.
- [grocy-telegram-bot](https://github.com/markusressel/grocy-telegram-bot) - Archived Telegram bot that reports overdue Grocy chores through the REST API.
- [grocy_autofood](https://github.com/trevor87/grocy_autofood) - Browser userscript that fills Grocy product data from Open Food Facts when adding a barcode.
- [grocy_cli](https://github.com/jglauche/grocy_cli) - Ruby command-line interface for Grocy, at an early proof-of-concept stage.
- [grocy_PowerBI](https://github.com/dotnjet/grocy_PowerBI) - Extracts Grocy data through its API for Power BI reports.
- [LPC-Grocy-Utils](https://github.com/MrNavaStar/LPC-Grocy-Utils) - Small utility application intended to make everyday work with Grocy easier.
- [Pantry Party](https://github.com/PantryParty/pantry_party) - Angular web app that connects to a Grocy server through its API and includes a setup wizard for it.

## Deployment

- [ansible-grocy-bare-metal](https://github.com/dfedde/ansible-grocy-bare-metal) - Ansible playbook that installs Grocy on a Debian server.
- [ansible-grocy](https://gitlab.com/corymollet/ansible-grocy) - Ansible playbooks that deploy Grocy with docker-compose on Fedora.
- [aws-grocy](https://gitlab.com/codingJWilliams/aws-grocy) - Terraform setup for running Grocy on AWS.
- [cloud-grocy](https://github.com/abhinavrau/cloud-grocy) - Script that deploys Grocy on AWS with TLS, DNS registration and daily database backups.
- [docker-apache2-grocy](https://github.com/mback2k/docker-apache2-grocy) - Personal Docker image that runs Grocy on an Apache2 web server.
- [docker-barcodebuddy](https://github.com/WoosterInitiative/docker-barcodebuddy) - Docker setup for Barcode Buddy, the barcode add-on for Grocy.
- [fly-grocy](https://github.com/paradox460/fly-grocy) - Configuration for running Grocy on fly.io with a persistent volume.
- [geek-cookbook Chart](https://artifacthub.io/packages/helm/geek-cookbook/grocy) - Helm chart last published in 2022.
- [Grocy dev server](https://github.com/Mik-/grocy-dev-server) - Scripts that set up a Grocy development server with TLS on port 8443 for testing on mobile devices.
- [Grocy Docker Compose](https://github.com/robertocmfgt/grocy) - Docker Compose file that deploys Grocy as a Portainer stack or on any Docker host.
- [grocy-compose](https://github.com/rickyjericevich/grocy-compose) - Docker Compose file for deploying Grocy.
- [grocy-container](https://github.com/girlpunk/grocy-container) - Dockerfile that builds a Grocy container image.
- [Grocy-Debian](https://github.com/Will711990/Grocy-Debian) - Install script that sets up Grocy on a fresh Debian system.
- [grocy-docker (grocy)](https://github.com/grocy/grocy-docker) - Community Docker setup, archived and marked as outdated.
- [grocy-docker (lukaskorte)](https://gitlab.com/lukaskorte/grocy-docker) - Fork of the community Docker setup with a Helm chart.
- [grocy-docker (rf152)](https://github.com/rf152/grocy-docker) - Docker containers for running Grocy.
- [grocy-docker2](https://github.com/kenandroid/grocy-docker2) - Container build setup for Grocy with a docker-compose quickstart that pins an image tag.
- [grocy-formula](https://gitlab.com/cremona-salt/grocy-formula) - Salt formula that deploys Grocy.
- [grocy-helm-chart](https://github.com/sofixa/grocy-helm-chart) - Archived Helm chart.
- [grocy-helm](https://github.com/RayeEvtuch/grocy-helm) - Unofficial Helm chart for installing Grocy on a Kubernetes cluster.
- [grocy-install](https://github.com/Tallyrald/grocy-install) - Scripts that install Grocy and its PHP requirements on Ubuntu 22.04.
- [grocy-platformsh](https://github.com/kotnik/grocy-platformsh) - Repository for running Grocy on Platform.sh by pushing it to a Platform.sh project.
- [grocy-server-termux](https://github.com/languagemaniac/grocy-server-termux) - Installation script that sets up a Grocy server on Android through Termux.
- [grocy_Ansible](https://github.com/MihailMecetin/grocy_Ansible) - Ansible playbook that installs Grocy on Ubuntu, with Azure scripts to create and delete the VM.
- [hw2k_grocy_ynh](https://github.com/7357-2022/hw2k_grocy_ynh) - YunoHost package fork of Grocy made for the HW2K website.
- [iocage-plugin-grocy (dacto)](https://github.com/dacto/iocage-plugin-grocy) - Plugin that installs Grocy on FreeBSD through iocage, with settings managed as iocage properties.
- [iocage-plugin-grocy](https://github.com/cykacookie/iocage-plugin-grocy) - Plugin that runs Grocy in a FreeBSD jail through iocage.
- [k8s-grocy (~johnhamelink)](https://git.sr.ht/~johnhamelink/k8s-grocy) - Kubernetes manifests that run Grocy.
- [k8s-grocy](https://git.sr.ht/~johnhamelink/k8s-grocy/) - Kubernetes configuration.
- [k8s-home-lab chart](https://github.com/k8s-home-lab/helm-charts/tree/HEAD/unmaintained/grocy) - Helm chart for Grocy, kept in the unmaintained folder.
- [LinuxServer Grocy container](https://github.com/linuxserver/docker-grocy) - LinuxServer.io image, deprecated in December 2026.
- [rockpro64 install log](https://github.com/refactoriel/rockpro64) - Installation log for Grocy, NextCloudPi and Armbian on a RockPro64.
- [Selfhosted Templates](https://github.com/SelfhostedPro/selfhosted_templates) - Portainer template collection that includes Grocy.
- [service_grocy](https://github.com/xXluki98Xx/service_grocy) - Archived Ansible playbook that deploys Grocy on a Hodgins server.
- [uberspace-helper](https://github.com/EV21/uberspace-helper) - Scripts that install and update Grocy on Uberspace hosting.
- [xneo1 Portainer stack](https://github.com/xneo1/portainer_templates/blob/HEAD/Template/Stack/grocy.yml) - Portainer stack file for Grocy.

## Other

- [grocy-docs](https://github.com/grocy/grocy-docs) - Community documentation, archived and marked as outdated.
- [wonton-plugin-grocy](https://github.com/geraldpeng6/wonton-plugin-grocy) - Wonton plugin that runs Grocy inside the Wonton app and creates a Grocy account for each household member.
