Did the whole process work? Is the sensor collecting data? 

## Visit the device

From within the library, open up a web browser on your computer.

In the URL bar of your browser, enter a URL that looks like this:

```
https://KY0069-003-refdesk.local/
```

That is, visit a URL that looks like your FCFS Seq Id combined with your device tag, with a hyphen in-between. In the example above, the FCFS Seq Id is `KY0069-003` and the device tag is `refdesk`. We put a hyphen in-between, and that gives us the URL for our sensor.

You should see a file called `log.json`. If you can access that file, it means your sensor is working.

The log also comes in handy if things ever seem to be going wrong. Not that we expect that to happen.

## Check it in a day or two

Every night at midnight, your sensor records data from the previous day. It will drop a visual summary of the data and update a CSV file.

In the `images` directory, you'll find visual summaries of the patron devices that were present. You'll see when the devices appeared, and for how long. A new image will appear every day at midnight.

The sensor also updates a `csv` file. It keeps track of:

* Devices seen
* When a device first appears during the day,
* When the device last appears, and 
* The number of minutes between the start and end times.

You can use this data in your budgeting and reporting processes.

## Processing the data

At some point, you might want to pull the CSV into a spreadsheet and do some number crunching. <!-- [We have a short primer on working with the sensor data](./WorkingWithTheData.md). -->