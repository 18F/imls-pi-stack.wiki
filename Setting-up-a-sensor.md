*This is speculative, for discussion. The story assumes a RPi.*

In the next version, we're considering multiple user stories:

1. A librarian wants to set up a single sensor for use in their library.
2. A library or state system tech wants to set up multiple (20+) sensors for deployment.

This suggests that the setup process has low barriers to entry, but is also amenable to easy repetition. We will focus on story #1, as the second story is essentially the same as the first, but with CSV files involved.

## Setting up a sensor

```
                             Rabbit                Build

Eratosthenes ──────────────────►
                Enter FSCS Id

                               ─────────────────────►
                                   Trigger build

             ◄───────────────────────────────────────
                    Email notification when ready

Eratosthenes ◄──────────────────
                Download image
```

Librarians (Eratosthenes, in this case) will need to be invited to an account on the Rabbit server by an administrator. (The "Rabbit server" is a [directus.io](https://directus.io) instance.) Once they have an account, they can log in and enter some minimal info regarding their sensor; this will likely be an [FSCS Id](https://www.techsoup.org/support/articles-and-how-tos/how-to-find-your-fscs-id-for-your-public-library), tag ("service desk"), and contact email. This will trigger a build on the backend, where we assemble an image ready for installation on a RPi. The librarian will get an email notification, and in the email can click to download their customized image. Once that image is installed, the sensor is ready to collect data.

Invisible in the above diagram is that we generate and enable an API key for the sensor at image build time. This way, every sensor has a unique key that we can use to rate limit and control access. Any given sensor should only be sending one message to Rabbit in a given 24h period.

