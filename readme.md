# Awesome Grocy [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

<a href="https://grocy.info"><img src="media/logo.svg" align="right" width="200" alt="Grocy logo"></a>

> Self-hosted web app for groceries and household management.

[Grocy](https://grocy.info) tracks what you have at home, what expires, what to buy, what to cook and which chores are due. This list covers software, hardware and writing made for it.

## Contents

- [Official](#official)
- [Forks and Alternative Servers](#forks-and-alternative-servers)
- [Mobile Apps](#mobile-apps)
- [Web Frontends](#web-frontends)
- [Barcode Scanning](#barcode-scanning)
- [Hardware](#hardware)
- [Label Printing](#label-printing)
- [Home Assistant](#home-assistant)
- [Automation and Notifications](#automation-and-notifications)
- [AI and MCP](#ai-and-mcp)
- [Recipes and Meal Planning](#recipes-and-meal-planning)
- [Receipts and Store Imports](#receipts-and-store-imports)
- [Nutrition](#nutrition)
- [Libraries and Command Line](#libraries-and-command-line)
- [Customization and Authentication](#customization-and-authentication)
- [Deployment](#deployment)
- [Guides and Videos](#guides-and-videos)
- [Community](#community)

## Official

- [Source code](https://github.com/grocy/grocy) - Web app for stock, shopping lists, recipes, meal plans, chores, tasks and batteries.
- [Website](https://grocy.info) - Features, live demos, changelog and the official add-on list.
- [Grocy Desktop](https://github.com/grocy/grocy-desktop) - Runs Grocy as a Windows application without a web server to manage.
- [Translations](https://app.transifex.com/grocy/grocy/) - Transifex project for translating Grocy.

## Forks and Alternative Servers

- [grocy-ng](https://github.com/grocy-ng/grocy-ng) - Community fork with built-in Docker support and security, API and interface fixes.
- [Grocy Next](https://github.com/miguelangel-nubla/grocy-next) - Fork that adds container inventory management.
- [Victual](https://github.com/datagen24/victual) - Hard fork that stores household data and uploads in PostgreSQL.
- [GrocyGo](https://github.com/strid3r21/GrocyGo) - Standalone server with a Grocy-compatible API for stock and shopping lists.

## Mobile Apps

- [Grocy Mobile](https://github.com/supergeorg/Grocy-SwiftUI) - Native client for iPhone, iPad, Mac and Apple Watch, on the [App Store](https://apps.apple.com/app/grocy-mobile/id1567803209).
- [Grocy KMP](https://github.com/patzly/grocy-kmp) - Client for Android, Wear OS and the web, and the successor of Grocy Android.
- [Barcode Buddy Android](https://github.com/Forceu/barcodebuddy-android) - Turns an Android phone into a scanner for Barcode Buddy, also on [Google Play](https://play.google.com/store/apps/details?id=de.bulling.barcodebuddyscanner).
- [Basil for Android](https://github.com/sabourinj/basil-android) - Android front end with native barcode scanning for stock checks, meals and shopping.
- [Stillroom](https://github.com/exquisiteskink/Stillroom) - Android companion for pantry, shopping, meals, chores and barcode scanning.
- [Provender](https://github.com/bolorundurovj/Provender) - Android and web client that shows what needs attention and books it in a few taps.
- [Grocy Shopping List](https://github.com/ruets/grocy-shoppinglist) - Shopping list app that keeps the cart in Grocy so several phones share it.
- [Pebble Grocy](https://github.com/pommesbude3/pebble-grocy) - Pebble watch app that shows the shopping list and syncs checked items.
- [Reserves](https://apps.apple.com/us/app/reserves-pantry-expiry/id6845044361) - Native iOS app for Grocy with barcode scanning, stock tracking and offline shopping lists, also usable without a server.

## Web Frontends

- [Restoqit](https://github.com/KenWeTech/Restoqit) - Companion that tracks expiring and low stock and imports store purchases.
- [Grocy Tablet](https://github.com/diesphink/grocy-tablet) - Tablet interface with product images and quick add and consume actions.
- [Grocy Meal Planning](https://github.com/Disane87/grocy-meal-planning) - Drag-and-drop meal planner in English and German.
- [Pantrybox](https://github.com/eric-heil01/Pantrybox-Core) - Mobile-friendly app for groceries, pantry, meals and recipes.
- [Pantry Raider](https://github.com/Syracuse3DPrintingOrg/PantryRaider) - Kitchen app on top of Grocy with AI photo import and a Raspberry Pi kitchen screen.
- [Kitchen Hub](https://github.com/Calsolum/kitchen-hub) - Raspberry Pi touchscreen dashboard for stock, makeable recipes and expiring food.
- [Modern Grocy](https://github.com/theYockaman/modern-grocy) - Responsive interface with barcode scanning for phones, tablets and fridge screens.
- [Grocy Batteries](https://github.com/LucaTNT/grocy-batteries) - Mobile dashboard for the battery tracker with one-tap charge logging.

## Barcode Scanning

- [Barcode Buddy](https://github.com/Forceu/barcodebuddy) - Takes barcodes from a scanner or phone and adds, consumes or opens products.
- [Grocy Companion CN](https://github.com/osnsyc/GrocyCompanionCN) - Scans items in and out and looks up details of products sold in China.
- [Grocy Scanner](https://github.com/manuel-rw/grocy-scanner) - Adds scanned EAN codes to stock and creates missing products.
- [grocr](https://github.com/k-leveller/grocr) - Terminal interface for scanning UPC barcodes into stock.
- [off2grocy](https://github.com/schoemi/off2grocy) - Browser extension that imports Open Food Facts product data, barcodes and images.
- [Grocy Multi-Source Barcode Lookup](https://github.com/darkvadehors/grocy-multisource-barcode-lookup) - Lookup plugin that queries several free product databases.
- [GrocyScan](https://github.com/Xiaoshizi1024/grocyscan) - Phone browser app that books stock in and out from the camera.

## Hardware

- [Wireless Grocy Barcode Scanner](https://github.com/tjhowse/wireless_grocy_barcode_scanner) - ESPHome conversion of a handheld scanner using an M5 AtomS3 module.
- [Grocy Reader](https://github.com/Dinth/grocy-reader) - Wall-mounted ESP32-S3 scanner with a screen and keypad.
- [ESPHome Grocy Barcode Scanner](https://github.com/zach-sb/esphome_grocy_barcode_scanner) - ESPHome scanner station based on a GM67 module.
- [Grocy Mealie Scanner](https://github.com/HarmEllis/grocy-mealie-scanner) - ESP32-S3 touch scanner for both Grocy and Mealie.
- [Grocy Scanner for Raspberry Pi](https://github.com/diogotcorreia/grocy-scanner-rpi) - Scanning station that consumes or opens products.
- [Basil Bulk](https://github.com/sabourinj/basil-bulk) - ESP32 touch panel for consuming and correcting bulk pantry items.
- [etag](https://github.com/lilyanavalley/etag) - Rust firmware for an e-paper shelf tag that shows a Grocycode.

## Label Printing

- [Labelyard](https://github.com/strausmann/labelyard) - Print server for Brother labels, driven by barcode scans and Grocy webhooks.
- [Brother QL Grocy Labels](https://github.com/sam159/brotherql_grocylabels) - Webhook service that prints DataMatrix or QR labels on Brother QL printers.
- [Grocy Label Printer Brother](https://github.com/miguelangel-nubla/grocy-label-printer-brother) - Flask label webhook for Brother QL thermal printers.
- [Thermal Print Node](https://github.com/malte-m-hansen/thermal-print-node) - Prints shopping lists and inventory on a thermal receipt printer.
- [ESC/P Label Printer](https://github.com/miguelangel-nubla/grocy-label-printer-escpos) - Flask server that prints Grocy labels on ESC/P thermal printers.
- [hass-niimbot](https://github.com/eigger/hass-niimbot) - Home Assistant integration for Niimbot printers, with an example that prints Grocy product labels.

## Home Assistant

- [Grocy Add-on](https://github.com/hassio-addons/app-grocy) - Community add-on that runs Grocy inside Home Assistant.
- [Grocy Integration](https://github.com/iamkarlson/grocy) - Maintained integration for stock, chores, tasks, batteries, meal plans and shopping lists, available in HACS.
- [Shopping List with Grocy](https://github.com/Anrolosia/Shopping-List-with-Grocy) - Integration that syncs to-do lists with the Grocy shopping list, with a [companion card](https://github.com/Anrolosia/Shopping-List-with-Grocy-Card).
- [Grocy Pro](https://github.com/DonTranQuiL/grocy-pro) - Integration with stock, shopping, chore and calendar entities and actions.
- [Mealie-Grocy Bridge](https://github.com/SniperWCW/Grocy-Mealie_Bridge) - Scores Mealie recipes by how much of each is in stock.
- [HA Family Hub](https://github.com/JVarhol/HA-Family-Hub) - Wall dashboard for calendar, meals, chores and lists with optional Grocy features.
- [Grocy Meal Plan Card](https://github.com/firstof9/lovelace-grocy-meal-plan-card) - Dashboard card for the meal plan.
- [Tasks and Chores Card](https://github.com/FamousWolf/grocy-tasks-chores) - Dashboard card for tasks and chores.
- [Grocy Cards](https://github.com/detobel36/grocy-cards) - Stock, shopping list and week planner cards.
- [Barcode Buddy Add-on](https://github.com/n15c/barcodebuddy-homeassistant) - Add-on that runs Barcode Buddy and creates unknown products from scans.
- [Meal Plan to Calendar Blueprint](https://community.home-assistant.io/t/grocy-meal-plan-to-calendar-sync-with-duplicate-check/964276) - Copies the meal plan into a calendar without duplicates.

## Automation and Notifications

- [Grocylink](https://github.com/c42u/grocylink) - Sends expiry alerts and syncs items with CalDAV calendars.
- [Node-RED Nodes](https://github.com/democratize-technology/node-red-contrib-grocy) - Flow nodes for stock, shopping lists, chores and batteries.
- [n8n Node](https://github.com/iotemylabs/n8n-node-grocy) - Community n8n node for stock, shopping lists, recipes, meal plans and chores.
- [grocy2mqtt](https://github.com/alkcxy/grocy2mqtt) - Publishes data such as the meal plan to MQTT topics.
- [Grocy List to MQTT](https://github.com/tjhowse/grocy_list_to_mqtt) - Publishes a shopping list over MQTT for a thermal printer.
- [Grocy Discord Bot](https://github.com/fam-hulten/grocy-discord-bot) - Posts low-stock alerts to a Discord webhook.

## AI and MCP

- [grocy-mcp](https://github.com/attmous/grocy-mcp) - Python MCP server and CLI for stock, lists and chores.
- [mcp-grocy](https://github.com/miguelangel-nubla/mcp-grocy) - Maintained TypeScript MCP server for Grocy.
- [Grocy MCP](https://github.com/rusty4444/grocy-mcp) - MCP server with tools for products, stock and shopping lists.
- [grocy-mcp-ng](https://github.com/mfrnd/grocy-mcp-ng) - MCP server and CLI for stock, shopping lists, recipes and chores.
- [grocy.AI](https://github.com/oli-z/grocy-ai) - Adds stock warnings, recipe ideas and receipt analysis using Gemini or OpenAI.
- [HomeClaw](https://github.com/asachs01/homeclaw) - Household assistant connected to Grocy over Telegram, WhatsApp or Discord.

## Recipes and Meal Planning

- [Recipe Buddy](https://github.com/georgegebbett/recipe-buddy) - Scrapes recipe pages and adds them to Grocy.
- [grocy-mealie-sync](https://github.com/HarmEllis/grocy-mealie-sync) - Two-way sync between Grocy stock and Mealie meal plans and shopping lists.
- [mealie-to-grocy](https://github.com/umbra-tech/mealie-to-grocy-recipe-sync) - Copies Mealie recipes with linked products and pictures.
- [mealie2grocy](https://github.com/mschnklhn/mealie2grocy) - Copies the Mealie shopping list into the Grocy shopping list.
- [Grocie](https://github.com/fmillone/grocie) - Scheduled worker that syncs recipes and ingredients between Mealie and Grocy.

## Receipts and Store Imports

- [grocy-rewe-connect](https://github.com/Craze1997/grocy-rewe-connect) - Imports REWE receipts.
- [Grocy Receipt OCR](https://github.com/erinalbers/grocy-receipt-ocr) - Reads receipt images and PDFs and adds the products to stock.
- [Penny](https://github.com/YuryFilipovich/Penny) - Extracts products from receipt PDFs with OpenAI and imports the ones you confirm.
- [receipt-radar](https://github.com/andrecedik/receipt-radar) - Imports Kaufland, REWE and EDEKA receipts and keeps a price history.
- [grocy-receipt-parser](https://gitlab.com/ahanselka/grocy-receipt-parser) - Parses emailed receipts and pushes purchases after you review them.
- [Lidl2Grocy](https://github.com/SordyGR/Lidl2Grocy) - Imports Lidl Greece digital receipts and splits spending between users.
- [Grocy Kroger Plugins](https://github.com/mtherien/grocy-kroger) - Looks up barcodes and availability at Kroger stores.
- [Woolies Cart Filler](https://addons.mozilla.org/en-US/firefox/addon/woolies-cart-filler/) - Firefox add-on that fills a Woolworths cart from the shopping list.

## Nutrition

- [Grocy Nutrient Tracker](https://github.com/Spearmint1058/grocy-nutrient-tracker) - Adds nutrient tracking through userfields and custom JavaScript.
- [Grocy Nutrients](https://github.com/serhovskyi/grocy-nutrients) - Logs what you ate from consumption and tracks calorie and macro targets.

## Libraries and Command Line

- [grocy-py](https://github.com/iamkarlson/grocy-py) - Python API client, the successor of pygrocy2.
- [node-grocy](https://github.com/democratize-technology/node-grocy) - JavaScript client for the REST API.
- [grocy-haskell](https://github.com/collinarnett/grocy-haskell) - Haskell client and MCP server.
- [Grocy Toolkit](https://github.com/democratize-technology/grocy-toolkit) - CLI that creates and removes units, locations and other entities from JSON files.
- [grocy-cli (Python)](https://github.com/zarguell/grocy-cli) - Dependency-free CLI for stock, recipes, meal plans, lists and chores.
- [grocy-cli (Go)](https://github.com/monsagri/grocy-cli) - CLI for products, stock and locations with Open Food Facts lookup.

## Customization and Authentication

- [grocy-tweaks](https://github.com/Spearmint1058/grocy-tweaks) - Custom JavaScript tweaks such as inline edits and quick navigation.
- [Grocy Nord Theme](https://github.com/asachs01/grocy-nord-theme) - Dark Nord color scheme applied with CSS.
- [Grocy OAuth Middleware](https://github.com/bboehmke/grocy-oauth) - Adds OAuth2 login.
- [Authentik Configuration](https://github.com/asachs01/grocy-authentik-config) - Reference setup for logging in through Authentik LDAP.

## Deployment

- [container-grocy](https://github.com/bbx0/container-grocy) - Container image built on the official PHP image.
- [docker-grocy (Dinth)](https://github.com/Dinth/docker-grocy) - Image that continues the LinuxServer.io build after its deprecation.
- [docker-grocy (itsh.cloud)](https://github.com/itsh-cloud/docker-grocy) - Rootless image for amd64 and arm64, rebuilt nightly.
- [Barcode Buddy Docker](https://github.com/Forceu/barcodebuddy-docker) - Multi-architecture image for Barcode Buddy.
- [grocy-helm](https://github.com/an0nfunc/grocy-helm) - Helm chart with optional ingress and HTTPRoute.
- [raven-helm-charts](https://gitlab.com/GeorgeRaven/raven-helm-charts) - Helm chart repository that includes Grocy.
- [TrueNAS](https://github.com/truenas/apps/tree/master/ix-dev/community/grocy) - App in the TrueNAS community catalog.
- [Umbrel](https://github.com/getumbrel/umbrel-apps/tree/master/grocy) - App in the Umbrel App Store.
- [Runtipi](https://github.com/runtipi/runtipi-appstore/tree/master/apps/grocy) - App in the Runtipi app store.
- [Proxmox VE](https://community-scripts.org/scripts?id=grocy) - Community script that creates a Grocy LXC container.
- [YunoHost](https://github.com/YunoHost-Apps/grocy_ynh) - Package that installs and upgrades Grocy on YunoHost.
- [NixOS](https://github.com/NixOS/nixpkgs/blob/master/nixos/modules/services/web-apps/grocy.nix) - Service module in nixpkgs.
- [Arch Linux](https://aur.archlinux.org/packages/grocy) - Server package in the AUR.
- [Coolify](https://github.com/coollabsio/coolify/blob/HEAD/templates/compose/grocy.yaml) - One-click service template for Coolify.
- [CapRover](https://github.com/caprover/one-click-apps/blob/HEAD/public/v5/apps/grocy.yml) - One-click app for CapRover.
- [Easypanel](https://github.com/easypanel-io/templates/tree/HEAD/templates/grocy) - Template that deploys Grocy on Easypanel.
- [Dokploy](https://github.com/Dokploy/templates/tree/HEAD/blueprints/grocy) - Template that deploys Grocy on Dokploy.
- [Arcane](https://github.com/getarcaneapp/templates/tree/HEAD/templates/grocy) - Compose template for the Arcane Docker manager.
- [DockSTARTer](https://github.com/GhostWriters/DockSTARTer-Templates/tree/HEAD/.apps/grocy) - Grocy app definition for DockSTARTer.
- [TrueCharts](https://github.com/trueforge-org/truecharts/tree/HEAD/charts/stable/grocy) - Helm chart for Grocy maintained by TrueForge.

## Guides and Videos

- [Automating Your Shopping List with Home Assistant and Grocy](https://philhawthorne.com/automating-your-shopping-list-with-home-assistant-and-grocy) - Article on connecting the two.
- [Grocy on Raspberry Pi](https://peppe8o.com/manage-your-home-stocks-like-a-pro-with-grocy-and-raspberry-pi/) - Installation and first steps.
- [Grocy from the Master Branch on Raspberry Pi OS](https://othmanalikhan.github.io/installing-grocy-on-a-raspberry-pi-with-apache) - Manual installation with Apache.
- [Getting to Grips with Grocy](http://blog.skullcinema.com/2025/05/getting-to-grips-with-grocy.html) - Setup notes comparing camera and dedicated barcode scanning.
- [Grocy with Zebra](https://breadnet.co.uk/grocy-with-zebra/) - Configures a Zebra handheld computer for scanning into Grocy.
- [Fridge Meets Smart Home](https://www.youtube.com/watch?v=ObXu-tLy468) - Video overview of Grocy with Home Assistant.
- [Let's Install: Grocy](https://www.youtube.com/watch?v=Ji15EjA36L4) - Installation video by Techdox.
- [Grocy ERP installieren](https://www.youtube.com/watch?v=yeCpZFSR2FA) - German installation video by BetterAdmin.
- [BitBastelei #485](https://www.youtube.com/watch?v=q0U--z_1vio) - German video tour of Grocy.
- [Installer un serveur Grocy avec un NAS Synology](https://www.youtube.com/watch?v=TJwKjkM7kZM) - French installation video for DSM 7.
- [Nie wieder Lebensmittel wegschmeißen](https://www.nerd-o-mania.de/wordpress/2020/07/28/nie-wieder-lebensmittel-wegschmeien-dank-grocy/) - German article on reducing food waste with Grocy.

## Community

- [Reddit](https://www.reddit.com/r/grocy) - The r/grocy subreddit.
- [Home Assistant Integration Thread](https://community.home-assistant.io/t/grocy-custom-component-and-card-s/218978) - Discussion of the integration and cards.
- [Home Assistant Add-on Thread](https://community.home-assistant.io/t/home-assistant-community-add-on-grocy/112422) - Support thread for the add-on.

## Footnotes

The [more projects](more.md) file lists small, early and personal projects. The [inactive projects](inactive.md) file lists archived, deprecated and stale projects, meaning no commits since January 2025. The [forks](forks.md) file lists forks of these projects that have changes of their own.

The logo comes from Grocy, which Bernd Bestel publishes under the MIT license.
