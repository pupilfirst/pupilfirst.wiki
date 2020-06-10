## Before you start

1. These instructions are meant to be used by experienced Ruby / Rails developers who are also familiar with the Javascript ecosystem. Please go through the entire documentation before beginning.
2. Pupilfirst is continuously updated (sometimes with multiple daily releases), and while we'll do everything we can to keep the upgrade process as simple as possible, it is inevitable that you'll encounter complex upgrade requirements. We recommend proceeding with a production deployment only if you are a developer, or have access to a dedicated development team.
3. At a few points in this guide, we'll direct you to third-party documentation of services that Pupilfirst consumes. You'll need to follow their documentation to set them up.
4. Consider deploying to your own server only after you've cloned the repository to your own system and have finished setting it up for development using instructions in [the main README file](https://github.com/SVdotCO/pupilfirst/blob/master/README.md). This will ensure that you're familiar with the platform's requirements and how things should look and feel when using a self-hosted version of Pupilfirst.
5. Do you think this guide could be improved? Please post an issue on this repo with your suggestions.

## Why Heroku?

Heroku is a [PaaS](https://en.wikipedia.org/wiki/Platform_as_a_service) provider that takes care of all network and hardware maintenance requirements for running web applications.

It also makes the deployment and update process extremely simple when compared to the use of traditional [IaaS](https://en.wikipedia.org/wiki/Infrastructure_as_a_service) providers.

## Steps on Heroku

1. [Sign up on Heroku](https://signup.heroku.com), and familiarize yourself with the [how Ruby apps run on Heroku](https://devcenter.heroku.com/articles/getting-started-with-ruby).
2. Create a new Heroku app, to which we'll deploy Pupilfirst.
3. Add the new Heroku app [as a git remote](https://devcenter.heroku.com/articles/git#for-an-existing-heroku-app).
4. Push the repository to your Heroku app: `git push heroku master`.

This should leave you with a Heroku app that already has an empty Postgres database attached to it.

The next section will require you to [configure your Heroku app](https://devcenter.heroku.com/articles/config-vars) by setting environment variables that control how Pupilfirst works.

### Configure Pupilfirst

1. Add configuration for [the file storage service](#file-storage-using-aws).
2. Add configuration for [the email service](#sending-emails-with-postmark).
3. Set `ASSET_HOST` to your app's fully qualified domain name (FQDN), which should look like `my-app-name.herokuapp.com`.

### Set up the database

Set up the database using the schema, and seed a few basic entries into the database. We'll use the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli) to execute the Rails tasks on the production environment.

```console
alice@laptop:~$ heroku run rails db:schema:load
alice@laptop:~$ heroku run rails db:seed
```

### Add the domain for the Heroku app.

We'll start a Rails console on Heroku and use it to add the FQDN for the new Heroku app to the list that is accepted by the web application.

```console
alice@laptop:~$ heroku run console
```

Once the console is ready, insert the FQDN for your app into the default school's `domains` table:

```ruby
School.first.domains.create!(fqdn: 'my-app-name.herokuapp.com', primary: true)
```

You can use this same process to add a custom domain. Make sure that only one domain is set to `primary: true`. This primary domain will be used to generate URLs in emails and such.

### Set up a user to sign in with

At this point, the database should have a single user in it: `admin@example.com`. You should set a password for this user and use it to gain access to the platform.

```ruby
user = User.find_by(email: 'admin@example.com')
user.update!(password: 'a secure password', password_confirmation: 'a secure password')
```

You **should** discard this user, later, via the school administration interface once you've added yourself as a school admin.

### Start the _dynos_

Finally, start the web and worker dynos on Heroku.

```console
alice@laptop:~$ heroku ps:scale web=1 worker=1
```

Now, if you visit the web address for your Heroku app, you should see the homepage for your school. You should also be able to sign in as `admin@example.com` to start working on your school.

## File storage using AWS

To allow users to upload files, and to retrieve them, we'll use AWS's S3. The service [has extensive documentation](https://docs.aws.amazon.com/AmazonS3/latest/dev/Welcome.html).

The following process is overly simplified, but is what you'll broadly need to do:

1. Create a new S3 bucket to store uploaded files.
2. Set up an IAM user with read & write permissions on the bucket.
3. Configure Pupilfirst to use the newly created bucket using the correct credentials. Refer `AWS_*` keys in `example.env`.

## Sending emails with Postmark

To set up Pupilfirst to send transactional emails, you'll need to [create a Postmark account](https://postmarkapp.com/manual), and add the `POSTMARK_API_TOKEN` environment variable with your account's API token.

Before proceeding with the next step, finish [Postmark's account approval process](https://postmarkapp.com/support/article/1084-how-does-the-account-approval-process-work), and make sure that outbound emails (such as sign-in emails) to domains other than your own are working.

### Setting up the _bounce_ and _spam complaint_ webhook

You can configure Pupilfirst to block sending of emails to user addresses that are hard-bouncing, or where the users have complained that messages are spam. To do so, create a webhook once you've gotten outbound mails working.

1. You can create webhooks by logging into your Postmark account, and heading to _Servers > Your Server > Your Message Stream > Webhooks > Add Webhook_.
2. The webhook should be pointed to: `https://your.school.domain/users/email_bounce`.
3. The _Bounce_ and _Spam Complaint_ options should be the events that are selected - there is no need to include the message content.
4. Add some _Basic auth credentials_, and use those values to configure the `POSTMARK_HOOK_ID` and `POSTMARK_HOOK_SECRET` environment variables on Heroku.

## Performance monitoring with Skylight

To enable performance monitoring with [Skylight](https://www.skylight.io/), sign up for a Skylight account and configure its credentials using the `SKYLIGHT_AUTHENTICATION` key.

## Signing in with OAuth

> **Warning:** These instructions, for signing in with OAuth, are _rough_. This feature will need to be made configurable before its documentation can be expanded / re-written.

1. Create OAuth apps for Google, Github, and Facebook, setting the redirect URI for each of these apps to `https://your.school.domain/users/auth/SERVICE/callback`, where service is one of `github`, `facebook`, or `google_oauth2`.
2. Set credentials for OAuth apps using environment variables (find required keys in `example.env`).
3. Set the `SSO_DOMAIN` environment variable to your fully qualified domain name (`your.school.domain`, for example).

## Troubleshooting

If you're encountering crashes or errors, the first thing you should do is check the server logs. You can watch the Rails `production.log` file on Heroku by using the `logs` command:

```console
alice@laptop:~$ heroku logs --tail
```