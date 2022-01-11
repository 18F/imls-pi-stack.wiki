The current version of the stack "works." The next version of the stack needs to set the stage for scaling, and be left in a state that the community can "own" the work going forward. These are both challenges. Also, our versions need names. I will refer to the current version as "Blueberry" and the next version as "Chokeberry." Why? Things need names, and chokeberries are both edible, decorative, and native to North America. Everything you could want in a berry, and... software. `(O_o)`

## current version (blueberry)

Currently, we have a very **manual** process. It will not scale.

1. A librarian goes to api.data.gov and manually requests an API key.
2. An email must be sent to Matt or James, telling them the key was created.
3. We "authorize" the key to submit data to the collection server.
4. The librarian sets up a "stock" Raspberry Pi. 
5. Then, the librarian must open a command line, paste a command into the terminal, thus running an installer for our software.
6. As part of the software setup, the librarian needs to type 14 word pairs into the Raspberry Pi; this is a "plain language" version of their API key.
7. The librarian needs to wait 24 hours to see if the sensor is working.

This is an **awful process**. It is a testament to the community, and the value of the data the sensors are producing, that *anyone* would be willing to go through this setup process. Our next version (Chokeberry) must improve this experience.

## next version: some hypothetical setups

Let's reimagine the setup. 

### scenario 1: sdc creates server, librarian sets up a sensor

First, what could it look like for an individual librarian? We'll assume an SDC office has created the server already.

1. A librarian buys an RPi kit.
2. They are sent an invite from their SDC to get the sensor software.
3. They visit the link they are sent. (We'll call this "the server.")
4. They are asked for two pieces of information:<br>
&nbsp;&nbsp;a. They search for and select their FCFS Seq Id.<br>
&nbsp;&nbsp;b. They enter a tag or other personal identifier.<br>
5. They are given a link to download the sensor software.
6. The software is a zipfile. They open it, and drag the contents onto a microSD card.
7. Put the card in the RPi, plug it in, and wait.
8. By visiting the server, they can see when their sensor was last active (accurate to the minute).

In Blueberry, there were many manual interventions. In Chokeberry, an SDC office could load a list of 1, 10, or 100 email addresses, push "send," and then the setup process "just happens" from their point of view. For the librarian, they copy files onto a microSD card, insert it, and then go back to the server in order to check for a "heartbeat" from the sensor. There's no command line, there's no entering API keys... it should "just work." (It won't, so we'll have to find the points of failure, and write debugging docs to support the community... but, there are many *fewer* points of possible failure in this hypothetical than there are in our current process.) 

### scenario 2: sdc creates server, and sets up lots of sensors

If we want to eliminate the librarian's role, an SDC shop could instead do the following:

1. Create a CSV of libraries (FCFS Sequence Ids and tags).
2. Load that into a small "tool" for creating microSD cards.
3. Rinse and repeat:<br>
&nbsp;&nbsp;a. Insert a microSD card.<br>
&nbsp;&nbsp;b. Click "create next card"<br>

Then, an SDC office could mail out microSD cards. The librarian setup would then look like:

1. Unwrap and assemble the Pi kit.
2. Insert the microSD card.
3. Plug it in.
4. Visit the server, and see if their sensor is live.

#4 can be free/open data, so they don't even need an account to see if things are working.

We could eliminate the librarian setup completely if the SDC shop orders the RPis, creates the cards, and delivers the completed sensors to the outlets. At this point, the librarian setup looks like this:

1. Plug in the sensor.

### why this matters

First, it **remains a distributed process**. It is not strictly tied to states or the Fed. For example, a single library system could run the server and set up one (or more) sensors in their libraries. Or, a state SDC office could set it up, and run 10-500 sensors off their own server. (The load on the server from sensors is very light.) A state could share their server with multiple other states. Or, the Fed could run a single server, and sensors talk directly to it. 

Second, it **hides complexity and allows for setup automation**. In Blueberry, the whole thing was "hand built." In the Chokeberry process, **we are building a server that builds sensors**. By doing this, we can automate many of the steps "behind the scenes," thus reducing the cognitive load of the librarian. We can also automate things for a central shop; an SDC that wants to create 50-100 of these can do so in a very automatic manner.

Third, it **maintains trust**. To create a sensor, you must first create a server. Then, the server administrator can send out "single-use" links to librarians, allowing them to create sensors. Our "chain of trust" is from the server admin to the person receiving the link. And, because we only allow the link to be used once, it cannot be shared. (It could be requested, and a Bad Librarian could send the link to a Malicious Librarian, who... sets up a sensor... not in a library? Or, they could hack their sensor and extract the access information for our server, and... insert bad data once per day? Fortunately, the attack surface for this project is small. Chokeberry is arguably more secure than Blueberry, though, so we are actually improving things on that front.)

## data extraction, reporting

Phase 4 must also address data extraction and reporting. 

With the introduction of a (proper) server component, we can anchor basic analysis and full data extraction there. For example, if we want the fundamentals to be "always available," then reporting things like "minutes/day," "minutes/month," and so on right on a "dashboard" makes sense. Then, being able to extract weekly, monthly, and annual data sets (or whatever we determine as "useful") for further manipulation can be added.

Given that all the server really does is 1) spit out sensor configs and 2) capture data, adding 3) the reporting of data will be straight-forward. If the data is default-open, then there should be no reason to require a password or access control in order to download/work with the data.

## design/build process

Our current version (Blueberry) taught us *a lot*. However, it was a pilot; a proof of concept. This version needs to be ready to go to production.

1. The server component needs a full DevSecOps treatment. We're thinking that the server-side should have (for example) a complete CI/CD infra within Github Actions. In this way, every time we modify the server code, it is built and tested automatically. 
2. The sensors need a full automation treatment as well. This is a bit harder (because it is designed to run on a Raspberry Pi), but we think we can do this in GH Actions as well.
3. We need to document more of the development and build process. It is documented now, but we need to make sure other developers can pick up the tooling and keep it going.
4. We need to cultivate a community who will maintain this work going forward. Community-building and cultivation takes time and effort; we don't get this "for free." It is a workstream.
5. We need to make sure the reporting tools are in place. It should be possible for a librarian or SDC to easily get data for their library (or state) directly from the server (or just on a dashboard), but it should also be possible to extract a CSV (for further processing in Excel/Sheets), and there should be an API (for more advanced queries). 

There's more here that needs to be thought through and documented. As it stands, Phase 4 will require the buildout of a server, a revision to how the sensors are built, and some significant behind-the-scenes/infrastructure work so as to make handoff to the community as smooth as possible.

### scaling and federation

Our approach to scaling is one of distributed systems. If the server/sensor stack works well for 50-500 devices within a single state, then it should be the case that other states can "easily" stand up their own server/sensor stack. If one or more states want to share, there should be no problem with this. If a single library system wants to run a handful of sensors, that should be easy. And, it should even be possible for a single librarian to run the entire server and sensor software on a single Raspberry Pi (an "all-in-one" solution). 

IMLS could, at a later point, run the server "centrally." It could do so to cover states that aren't running their own systems. To "federate" the systems that already exist, it would (essentially) become a game of pulling data from the existing servers and integrating it into a central source. We believe federation is beyond the scope of Phase 4; however, in a decentralized system, federation really becomes a question of scripting the "pull" of data from all of the individual servers, which (given an open API) should be very straight-forward.

## conclusion

Phase 4 is about scaling: scaling community participation, community ownership, and having a software foundation that can live on without direct intervention from the originators of the project. We think the notes (above) get us started, but more conversation and an iteration re: detail (and some prospective ordering for agile work sprints) is needed.