# Free Self-Hosted Help Desk & Shared Inbox

<div align="center">

<img src="public/img/logo-300.png" width="180" height="180" />
<br/><br/>

[![PHP version](https://img.shields.io/badge/PHP-7.1%2B-blue.svg)](README.md)

</div>

**Fixnest** is the super lightweight and powerful free open source help desk and shared inbox built with PHP (Laravel framework). Now you can enjoy a free help desk solution without giving up privacy or locking yourself into a service you don't control. Fixnest has been developed from scratch and is not using any copyrighted materials.

If you want to support the project feel free to **star this repository**. It helps to increase the visibility of the project and let people know that it is valuable. Thanks for your support!

![Fixnest](public/img/screenshot.png)

## Table of Contents
   * [Demo](#demo)
   * [Features](#features)
   * [Mobile Apps](#mobile-apps)
   * [Requirements](#requirements)
   * [Installation](#installation)
   * [Cloud Hosted](#cloud-hosted)
   * [Modules](#modules)
   * [Tools & Integrations](#tools--integrations)
   * [News & Updates](#news--updates)
   * [Contributing](#contributing)
   * [Screenshots](#screenshots)

## Demo

Configure and run your own instance following the installation instructions below.

## Features

  * No limitations on the number of users, tickets, mailboxes, etc.
  * 100% Mobile-friendly.
  * Multilingual: English, Catalan, Chinese (Simplified), Chinese (Traditional), Croatian, Czech, Danish, Dutch, Finnish, French, German, Hebrew, Hungarian, Italian, Japanese, Kazakh, Korean, Norwegian, Persian, Polish, Portuguese, Romanian, Russian, Spanish, Slovak, Slovenian, Swedish, Turkish, Ukrainian.
  * Seamless email integration.
  * Supports modern Microsoft Exchange authentication.
  * Fully supports screen readers (for visually impaired).
  * Built with strong focus on security.
  * Web installer & updater.
  * Starred conversations.
  * Forwarding conversations.
  * Merging conversations.
  * Moving conversations between mailboxes.
  * Phone conversations.
  * Sending new conversations to multiple recipients at once.
  * Collision detection – notice is shown when two agents open the same conversation.
  * Push notifications.
  * Following a conversation.
  * Auto reply.
  * Internal notes.
  * Automatic refreshing of the conversations list without the need to reload the page.
  * Pasting screenshots from the clipboard into the reply area.
  * Configuring notifications on a per user basis.
  * Open tracking.
  * Editing threads.
  * Search.
  * And more…

Need anything else? Check the project documentation for customization options.

## Mobile Apps

Mobile apps support the same functionality and modules as the web version of your Fixnest installation. Both support agents and administrators can use mobile apps.

## Requirements

Fixnest is a pure PHP/MySQL application, so it can be easily deployed even on shared hosting.

  * Nginx / Apache / IIS
  * PHP 7.1 - 8.x
  * MySQL 5.0+ / MariaDB 5.0+ / PostgreSQL

There are no minimum system requirements (CPU / RAM) – Fixnest will run on any system.

## Installation

1. Configure your web server (Nginx/Apache/IIS)
2. Set up database credentials in `.env` file
3. Run database migrations: `php artisan migrate`
4. Clear cache: `php artisan fixnest:clear-cache`
5. Configure web server to point to the `public` directory

## Cloud Hosted

Deploy Fixnest on your own infrastructure for full control and privacy.

## Modules

Fixnest supports a modular architecture for extending functionality. Modules can be installed to add features as needed.

## Tools & Integrations

  * REST API for integrations
  * Module system for custom extensions
  * Webhook support for automation

## Contributing

Contributions are welcome! Please follow standard open source practices for submitting improvements.

## Screenshots

Screenshots can be found in the `public/img/` directory.