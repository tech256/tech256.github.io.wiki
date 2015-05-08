## Summary

The purpose of this page is to capture the details of how tech256 is setup and run.

### tech256.com

The domain was purchased in April 2015 by [Jay Hayes](https://github.com/iamvery) via Hover. The site itself is hosted by [Github Pages](https://pages.github.com) with [CloudFlare](https://www.cloudflare.com) in front.

### tech256.slack.com

This is a free [Slack](https://slack.com) team.

#### Invitations

Invitations to the Slack team are automated with [an app](https://github.com/tech256/inviter) running on [Heroku](https://heroku.com).

#### Current Integrations

* Slack Real Time Messaging API (r2d8)
* Giphy (/giphy)
* GitHub
* Google Drive
* Google Hangouts (/hangout)
* Twitter

### R2-D8

[R2-D8](https://github.com/tech256/r2d8) is a [Lita](https://www.lita.io) bot for our Slack team. It runs on [Heroku](https://heroku.com).

### report@tech256.com

Emails are forwarded via [Mailgun](https://mailgun.com) to a [Google Group](https://groups.google.com) which serves as an aggregate for all moderators' email addresses.