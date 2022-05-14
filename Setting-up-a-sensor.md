*This is speculative, for discussion. The story assumes a RPi.*

In the next version, we're considering multiple user stories:

1. A librarian wants to set up a single sensor for use in their library.
2. A library or state system tech wants to set up multiple (20+) sensors for deployment.

This suggests that the setup process has low barriers to entry, but is also amenable to easy repetition. 

We will focus on story #2, as this maps to our most immediate use-case. This story also assumes a custom approach as opposed to using a COTS solution. (This is considered separately for comparison.)

## Multiple sensor setup

In a multiple-sensor-setup scenario, we will make some assumptions. Our tech, Ada, is going to be wrangling the sensors for multiple libraries. We're going to make some assumptions about Ada. 

1. Ada is comfortable working on the command line. Specifically, Ada can:
    * Install software via `apt get`
    * `git clone` a repository
    * Run commands as `sudo`
    * Do this work on a machine connected to the Internet.
2. Ada has friends, and repetitive work can be performed by a (small) team.

Our goal in setup is:

1. To assign an [FSCS Id](https://www.imls.gov/research-tools/data-collection) to every device. 
2. Assign a unique API key for writing data to the storage server.

There's (at least) three steps involved in this process:

1. Gathering the data for the sensor setup.
2. Generating images to be written to the cards.
3. Writing the cards.

### Gathering the data

We think driving this from a CSV makes sense. (The government is powered by spreadsheets.)

We'll need the FSCS Id for the library system down to the branch level. We'll need a tag, which is a short, free-form string. And, then, we'll need an API key. 

To start, we'll ask Ada to construct a CSV that has a row for every library she wants to set up.

| FSCS Id | tag |
| ------- | --- |
| GA0011-023 | 1 |
| GA0011-022 | 1 |
| GA0011-021 | 1 |
| GA0011-021 | 2 |

The `tag` makes more sense when an individual librarian is setting it up; they might give it a descriptive name, like "front desk." Here, because Ada does not know where they will go, she might just number them. If she has an internal inventory system, she could instead use that number/id as the tag. The constraint that our tool will enforce is that every Id and tag *combination* must be unique. So, we will accept a CSV file like the one above, but we will reject this one:

| FSCS Id | tag |
| ------- | --- |
| GA0011-021 | 1 |
| GA0011-021 | 1 |

Why? Because we would have two sensors in the DB that are indistinguishable. *Only you can prevent bad data. Only you*.

### Assigning API keys

Once you have this data, we will provide a tool that lets you assign a *unique* API key to each sensor. This way, we can monitor and enable/disable every sensor individually. 

We can imagine a tool like

```
imls-assign-keys <csv>
```

that expects an administrator-access API key to be stored in `~/.imls-key`, and given the CSV produced above, outputs a file like the following:

| FSCS Id | tag | key | 
| ------- | --- | --- |
| GA0011-023 | 1 | 1ES1avqmAe2B9ukF |
| GA0011-022 | 1 | wZF2QnEPFwPzlGa2 |
| GA0011-021 | 1 | fNRprvcD2TSC1ckI |
| GA0011-021 | 2 | PKc1Vy4WdlyCo9lS |

When the `assign-keys` tool is done running, we assume it has communicated with the API server to generate those keys, and they have all been marked as "active." 

### Generating images

Next, we can begin the process of generating ISOs for the microSD cards.

```
imls-generate-isos <keyd-csv>
```

Taking in the CSV above, we can generate one ISO for each line in the file. Those ISOs will be complete images, ready for transfer to a microSD card. "Complete" here means that they will have a Raspberry Pi OS, configuration data for setup and update, and the necessary API keys for communicating data to the server.

### Writing ISOs

We can provide a short wrapper script (likely in `bash`) to consume a directory of ISOs and write microSD images. After an image is written, we will delete the ISO, saving local disk space. The ISOs can always be regenerated using the tooling from the previous step.

```
imls-write-isos <directory>
```

The script will prompt for a card, write the image, delete it, and repeat.

### Testing

Testing is... tricky. You'll have to plug the device in, let it go through a first-boot setup, and then check the data server to see if the device is saying HELO. Because the sensors only report data once per day, we won't know they're "ok" until 24 hours have passed (if we watch for data). They do say "hello" every minute (a pulse check), so a simple way for Ada to check if her sensors are working and talking to the server will be necessary.


## Setting up a sensor - server-driven

We have given thought to how we would do this on the server. This would be a model to enable an individual librarian to set up their sensor with substantially less knowledge of the command line. It requires an interface and work on user interaction mapping. What follows is a sketch for how we might proceed, but it serves primarily as a placeholder for future work.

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

