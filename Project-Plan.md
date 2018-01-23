# Project Plan

Last updated: January 23

## Overview

We're partnering with [Atlanta Legal Aid Society](https://www.atlantalegalaid.org/), which helps low-income people meet basic needs through free civil legal services. Most homeowners in Georgia qualify for a [property tax homestead exemption](https://dor.georgia.gov/property-tax-exemptions). However, older people often do not apply for the benefit, as they're unaware or unable to follow the online process.

Here's the [current online process](https://www.qpublic.net/ga/fulton/homestead_inst.html). Before working on this project, imagine yourself going through the process and figuring out how to apply for the homestead exemption.

We're very much inspired by [GetCalFresh](https://www.getcalfresh.org/)

## Accessibility

A typical user of this application:

* Is probably older and retired
* May have a disability like poor vision or blindness
* Is on a cheap Android phone
* Does not use a computer regularly

## Security

Because we're asking for personally-identifiable information (PII), we must follow web app security best practices at every step of development.

## Tech Stack

We're definitely going to be using Nuxt.js, a framework for building universal Vue.js applications.

* Nuxt.js
* Vue.js

We'd also like to explore building the app on the [JAMstack](https://jamstack.org/). Can the Nuxt app be hosted as as a static website that talks to some back-end API? If so, let's try using AWS technologies to host it:

* S3 for the static assets (HTML/CSS/JS)
* Lambda for background processing like generating the PDF and emailing it out
* CloudSync for GraphQL

