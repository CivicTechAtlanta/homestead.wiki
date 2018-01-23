Last updated: January 23

Issue tracking is on [GitHub Issues](https://github.com/codeforatlanta/homestead/issues). To be added to this project as a collaborator, message Luigi on Slack.

Slack chat is in #homestead-application. Sign up to the [Code for Atlanta Slack](http://slack.codeforatlanta.org) if you're not yet on it.

## Overview

We're partnering with [Atlanta Legal Aid Society](https://www.atlantalegalaid.org/), which helps low-income people meet basic needs through free civil legal services. Most homeowners in Georgia qualify for a [property tax homestead exemption](https://dor.georgia.gov/property-tax-exemptions). However, older people often do not apply for the benefit, as they're unaware or unable to follow the online process.

Here's the [current online process](https://www.qpublic.net/ga/fulton/homestead_inst.html). Before working on this project, imagine yourself going through the process and figuring out how to apply for the homestead exemption.

We're very much inspired by [GetCalFresh](https://www.getcalfresh.org/), a better way for residents of California to apply for SNAP (food stamps). GetCalFresh is a *Digital Assister*. It helps the applicant navigate a previously-difficult and time-consuming process. It presents the applicant with a significantly better user experience than what already exists. Similarly, this project will:

1. Present an accessible, mobile-friendly, secure web form as a series of easy-to-follow steps.
2. Guide the user through the process of determining their Parcel ID.
3. Allow the user to upload their documentation (pictures or scans of their drivers license and vehicle registration).
4. Use a background job to send off an email with attachments to the correct Fulton county email address.

## Accessibility

A typical user of this application:

* Is probably older and retired
* May have a disability like poor vision or blindness
* Is on a cheap Android phone
* Does not use a computer regularly

As such, we are taking an [accessibility-first](https://www.24a11y.com/2017/accessibility-first/) approach to this project. We will ensure that the user experience is fully accessible for those with poor vision and blindness. The [HTML markup must be maximally-compatible](http://a11y-style-guide.com/style-guide/section-forms.html) with screen readers. The color contrast between visual elements should be sufficiently high.

For styles, we will use the [U.S. Web Design Standards](https://standards.usa.gov/). Providing CSS/SCSS to make web pages look modern and trustworthy, the standards incorporate best practices on accessibility (a11y). There's a static mockup of the [homestead application as a single page](https://codeforatlanta.github.io/homestead-static/index.html) using the U.S. Web Design Standards.

## Security

Because we're asking for personally-identifiable information (PII), we must follow web app security best practices at every step of development. We will use HTTPS for everything and data collection will be kept to a minimum. When we do collect sensitive data, we will encrypt it.

## Tech Stack

We're going to be using [Nuxt.js](https://nuxtjs.org/guide), a framework for building universal [Vue.js](https://vuejs.org/) applications.

We'd also like to explore building the app on the [JAMstack](https://jamstack.org/). Can the Nuxt app be hosted as as a static website that talks to some external back-end API? If so, let's try using AWS technologies to host it:

* [S3](https://aws.amazon.com/s3/) and [CloudFront](https://aws.amazon.com/cloudfront/) for the static assets (HTML/CSS/JS)
* [Lambda](https://aws.amazon.com/lambda/) for background processing like generating the PDF and emailing it out
* [AppSync](https://aws.amazon.com/blogs/aws/introducing-amazon-appsync/) for GraphQL

