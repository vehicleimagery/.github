# Security

## Reporting a vulnerability

Please do not open a public issue.

1. Go to the repository, open the **Security** tab and choose **Report a vulnerability**. The report is only visible to you and to the maintainers.
2. If you cannot use that form, write through the [contact page](https://vehicleimagery.com/contact) and say that it is a security report. Leave out the details, we will agree on a private channel first.

Helpful details are the package and its version, the steps to reproduce the problem and what an attacker could reach with it.

## Supported versions

Fixes go into the latest published version of each package.

## If an API key leaked

A key in a public repository, a screenshot or a browser bundle should be treated as leaked. Tell us through the [contact page](https://vehicleimagery.com/contact) so that we can replace it. Do not send the key itself.

To keep it from happening:

- store the key in an environment variable or in the credential store of your platform
- call the API from your server, never from the browser
- pass only the finished image link to the page
