# WP SweepBright PRO

3rd party WordPress plugin for SweepBright.

## Requirements

- PHP 7.1+
- [Advanced Custom Fields PRO](https://www.advancedcustomfields.com/pro/)
- Yearly license (€99,00 annually, per website).

## Features

- Seamless synchronization between properties
- Integration with [Advanced Custom Fields PRO](https://www.advancedcustomfields.com/pro/) for easy data manipulation
- Ability to return JSON
- Built-in contact form synchronization with SweepBright
- Easy multi-language support

## Table of Contents

1. [Changelog](1.-changelog)
2. [Installation](2.-installation)
3. [Dashboard](3.-dashboard)
4. [Settings](4.-settings)
5. [Publishing in SweepBright](5.-publishing-in-sweepbright)
6. [Retrieving data](6.-retrieving-data)
7. [Helpers](7.-helpers)
8. [Filtering properties](8.-filtering-properties)
9. [Multilanguage](9.-multilanguage)
10. [REST API (JSON)](10.-REST-API-JSON)
11. [License](license)
12. [Terms & Conditions](terms-&-conditions)

## Why a yearly license?

SweepBright uses [webhooks](https://en.wikipedia.org/wiki/Webhook) for publishing properties to your website.
The webhook for publishing properties is responsible for retrieving and storing all of the property's information and store it in a database.

We've noticed that webhooks aren't always fully reliable. Especially when you're dealing with a lot of scheduled publications on larger or very active real estate websites.

We've solved this by creating our own webhook server which acts as a "man in the middle" between SweepBright and your own website.
When a publication is scheduled within SweepBright it will first connect to our webhook server and afterwards schedule it for publication back to your website. One of the benefits of our webhook server is reliability by scheduling one publication at a time so that it doesn't overload your website, resulting in a time-out error.

## How to get a license?

In order to retrieve your license, please contact [sales](info@compagnon.agency).

## Copyright

Copyright (C) Compagnon Agency - All Rights Reserved.\

- Unauthorized copying of this plugin, via any medium is strictly prohibited.\
- This plugin is intellectual property of Compagnon and may not be redistributed.\

Last edited by Falko Joseph <falko@compagnon.agency>, March 2021

[[https://compagnon.agency/wp-content/themes/compagnon/assets/img/sweepbright.png | width=150px | alt=Compagnon SweepBright Certified Partner]]