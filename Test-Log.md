# Test Log

Notes amassed from various testing. Maintained in reverse chronological order, with entries for separate dates. If things get out of hand, I'll consider pushing things into separate monthly pages.

## 30-Jan-2023

The system has run for months without intervention. However, this morning things fell over; as expected, the ADC's 2.5V range finally bit me in the backside. This morning was the "coldest" in terms of a fairly cool morning (mid-60's F) combined with really rainy weather yesterday, so the tank didn't build much temperature at all yesterday. As a result, everything was quite cold and the tank and return temps dropped below 25C last night, resulting in the divider going out of range for the ADC.

I'll look at switching the voltage divider from the onboard 5V supply to the 2.5V available on the RPi header, but for now, I'm going to just patch things so that if the ADC can't come up with a valid conversion, the system will fall back on some fixed low temperature value (maybe 24C or so) for those channels.

[https://github.com/Smegheid/water_heater/commit/9c2f73ffb096c188fc7539b319cd059b02ff26c8](9c2f73f) is the workaround for this. It's technically at the wrong level (in the thermistor value conversion rather than the result of the ADC conversion) but it was the easiest place to put it for now.

## 14-Jun-2022

Log entries are definitely slowing down now that the system is fairly stable and producing hot water on a daily basis.

Did a [test on the 10th ](http://192.168.0.236/cgi-bin/graphss.cgi?start=Fri+Jun+10+05%3A01%3A41+HST+2022&end=Fri+Jun+10+11%3A01%3A41+HST+2022&graph1=water_heater_temps&zoomin=+Zoom+In+%28%2B%29+&graph2=water_heater_temp_delta) where the pump was turned on manually at about 7:40am, just to see what would happen. This was on a clear day without any of the light overcase we get some days (like today). 

The test showed this is too early a start time, as proved by the fact that the tank lost around 1.5C until it started to rebound around 7:45am. However, having a record of an actual test was useful.

Knocked 20 minutes off the start time for now to turn on the pump at 8am. This could be shaved a little closer, but I don't see the need to squeeze every last drop out of the heater.

Not sure what to do throughout the year, or if it's even important to vary the start and end times over the course of a year. While we don't have much in the way of seasons, there is some variation through the year, with a little over 13 hours of daylight at the end of June to a little under 11 at the end of december. Since this is predictable, the system might want to adjust the thresholds each day based on sunrise and sunset, rather than just turning the pump on a bunch of times first thing in the morning in winter just to discover that it is indeed still not light enough to heat water.

## 03-Jun-2022

Not much to say for today. Added a script to do status updates via inotify rather than polling (#3), seems to be going ok. Otherwise, haven't had a huge amount of time to look at this.

Shower at 1:35pm did cause the delta to plummet, resulting in the pump tripping off for a bit. Usual thin where the delta gets very sensitive to water use when the tank's hot. Started back up again a couple of minutes after the shower stopped.

Supply sensor shows a decent jump when water is used so long as things have been quiet for a while. Not sure how to roll that in to a guess that the system should keep pumping even if the delta drops, not how to detect multiple usage on/off events in a short period. Decay time on the fitting is quite long.

When settled, supply temperature shoots up by several degrees in the space of a single update on first use. In this case, it went from around 45C to 53C in one update. The kitchen tap was used about 15 minutes later, by which time the temperature had settled to about 50C. That caused a 2C jump in one update.

Also considering whether we can do something with a rate calculation. However, as things warm up the rates get to the point where it takes a few minutes to tick up by  a tenth of a degree, and since that's the resolution of the temperatures at the moment, the timing of that one tick messes with rate calculations rather badly.

## 02-Jun-2022

Pump was started as expected first thing in the morning, so the GPIO control is looking good. Very glad
we now have that instead of the wifi plug.

Discovered yesterday that the reason the "pump" temperature didn't track the water out of the tank being pumped to the panel is because it was on the wrong channel. I thought at first the tape had come off and the thermistor was flapping in the breeze, but it's because this was reading the wrong channel, which was the spare thermistor (white wire) that at the time was flapping in the breeze. Sorted that out late yesterday, left overnight for testing. 

Also going to tape the spare sensor to the fitting for hot water out of the tank to the house (call it "supply" or something?). Dunno if this will be useful for control purposes as it probably takes too long to settle once the water is turned off, but it might be handy just to graph and have the info on hand to correlate against the behaviour of the control side? Having more data is rarely bad. It might also give us a guess at what the tank's electrical heater does when it's on; if it's a storage heater, then the fitting will presumably be warmish.

Today is cloudier than yesterday, so the system might struggle to heat in comparison.

Never mind, it did manage to get to the temperature limit after all. It's actually somewhat impressive -
there's been a thin layer of cloud pretty much all day, with periods of thicker clouds. It started bouncing
off the limit a bit after 2pm.

Relay control looks good. It's been turning off as we hit the limit, with short periods of being on again as the tank 
cools. It looks right; there's a spike of hot water down the return when the system turns on, and the tank temperature
comes up again. Happy enough with the GPIO control.

Checkins coming for the changes to add the hot water supply to the house to the graphs.

## 01-Jun-2022

Fiddled with the timing for the backoff and recovery delay that was added yesterday. Made sure that
the period between delay reductions is longer than the minimum time it takes to let the output from 
the panel settle and the number of consecutive low temp samples needed to decide that the pump should
be turned off.

Added graphs for raspberry pi CPU temperature and available memory so that stuff's not going unnoticed.

Sun was direct and strong today. Hit the tank limit a little before 1:30pm. Oh, and speaking of which,
there's an oops in the current threshold. The comment on the threshold indicates 135F, but that doesn't
correspond to 55.7C. I know I was thinking of lowering it a bit anyway, but I don't remember why I chose
that as a tank temperature. Might have corresponded to something I was seeing at the kitchen tap, which
is the hottest tap in the house.

DLI relay arrived this morning. Looks like a solid piece of kit, which isn't too surprising. Working
on GPIO control for the pump, but hit a weirdness for GPIO initialisation where exporting a GPIO in
sysfs initially shows `root` group permissions on the various controls. This takes less than a tenth of
a second to settle by and large, but that's forever even in script land. Needs a delay function.

Another argument for adding hysteresis at the hot end: after shutting down for max temp at around 1:30pm,
the tank finally dropped below the threshold about an hour later. The pump turned on at about 2:30pm,
and that lasted for about the shortest time possible - a big spike of over 90C on the panel was seen, and
the slug of extra hot water ramped the tank up to 56.1C almost immediately. There were several updates
where the temperature climbed a tenth of a degree each time, and the whole thing blasted right past the
maximum threshold by several tenths.

3:12pm: The system struggles with a shower at this time of the day at max temp. The sun is still out, but
with cold water being supplied to the tank, the system has trouble keeping up with the pump on. There is 
probably hot water being supplied from the panel, but the return fitting temperature oscillates across the
tank temperature and does so slowly enough that it eventually spends too long with the return below the 
tank temperature. There probably isn't much I can do about that without a working panel sensor.

The exponential backoff appears to work with the increase in the period between reductions. With the 
shower on, there were three periods where the pump was turned off, first of 120 sec, then 240 then 480
seconds. At the end of the last pump off delay, this was doubled again to 960 sec.

http://192.168.0.236/cgi-bin/graphss.cgi?start=Wed+Jun+1+14%3A55%3A34+HST+2022&end=Wed+Jun+1+15%3A55%3A34+HST+2022&graph1=water_heater_temps&graph2=water_heater_temp_delta

The shower was turned off part of the way through the last of these, and the system has settled again and
is heating consistently. The heating state seems to be successfully ticking over every 180 sec and subtracting 
120 from the next delay time; it's been observed to drop through 840, 720, 600, 480 and 360 sec so far, each 
time waiting at least 3 minutes between steps.

Walked away for a bit, and it's back at 120 sec.

4:45pm: still trying, but at this time of day there isn't a whole lot left. Managing to slowly make another tenth or
two in the tank, but that's about it. Going to shut the pi down in a sec so I can get set up to test the GPIO
relay controls.

5pm: done for the day at 55.2C.

5:50pm: pi is now wired up to the relay. I changed my mind on the GPIO pin to use for control, 
settling on GPIO26 instead. Looking at the [pinout](https://learn.sparkfun.com/tutorials/raspberry-gpio/gpio-pinout),
pin 26 is at the far end of the GPIO header along with a ground, and connecting leads to it looks
like a complete no-brainer compared with having to count a bunch of pins to find GPIO4.

Initially I had a bit of a moment when everything was plugged in and the relay didn't switch on command.
I figured it out after checking the output with a multimeter - because the input is optoisolated, polarity
matters for a DC control signal. I swapped the leads around, and it works perfectly. Honestly, this thing
looks like it'll be a godsend, especially at its price.

## 31-May-2022

Today looks like there will be decent periods of direct sun. As an experiment, I've brought the
start time in to 8:20 to see how that works at this time of year.

8:20am: system started up as expected. No huge slug of hot water seen at return the way we get
if the panel has been in major sun for a while, but it does appear to have capacity as the delta
temperature stayed positive.

8:45am: The delta settled at a little over 1C and has now sat there for 25 minutes. The tank is
reading up 3C from where it started (now 34.0C) and had gained about 1.5C by 8:30, so there was
some value in getting going earlier. True, that's just the temperature at wherever the sensor is
in the tank, and we don't know how much this actually matters, but I'd hope that the water is
pumped such that it's not just circulating the top layer of hot water.

11:30am: another sunny day today. Tank passed 48C already, nearly an hour ahead of what the system
managed yesterday. It might start to drop off a bit as there have been a few short periods of
partial cloud, but still hoping to test what happens when we hit the temperature limit. Still
concerned about the lack of hysteresis at the limit.

12:25pm: ran the shower for a short time coinciding with a brief period of cloud. This caused the
system to shut down as the delta plummeted. The interesting part is that even though the sun is
out, as of 40 minutes later the return temperature has only just started to climb past the tank's
temp again. May have been exacerbated by use of kitchen tap about 10 minutes ago.

Tempted to manually poke the pump to see what would happen if it were on under these
conditions, as I'm not sure the system is making the right decision right now.

1:07pm: manually turned pump on. Return temperature skyrocketed, briefly claiming 90+C before
exponential fall again, so it's not completely beyond belief. The tank temperature has gone
shooting up, more than a degree in the last 10 minutes or so.

  http://192.168.0.236/cgi-bin/graphss.cgi?start=Tue+May+31+12%3A20%3A27+HST+2022&end=Tue+May+31+14%3A9%3A29+HST+2022&graph1=water_heater_temps&graph2=water_heater_temp_delta

1:18pm: the delta has levelled off at 3C, which is expected at mid-day with lots of sun. The
panel is plenty capable of heating water right now, so it being left off was the wrong approach.

Need to rethink the restart state. The delta-based view of things is obviously not the correct
approach for these circumstances, at least not when the tank water is warm. Perhaps go back to
considering running the pump in an exploratory fashion when the tank is hot? What should we do
about losing tank temperature, though?

Maybe something where we have an exponential back-off? We run the pump for a few cycles, and if it
doesn't show hot water, we turn off and wait for 5 minutes. Once those are up, we try again and
wait 10 minutes if no hot water, etc? That way we're not running the hot water from the tank up to
the pump 30 sec out of every 5 mins just to see there's no heating at that time.

Similarly, if we can make hot water, then we either back down to a minimum timeout period again,
or we do some other form of division. Maybe we do something where we drop by a minute for every
X minutes of continal heating we get, so we don't clobber a long timeout immediately if there's
a short period in between clouds, but we gradually make the system less sensitive the longer we
go for?

Sounds kind of complicated, but possibly worth doing. Taking a peek now.

2:40pm: after a couple of hiccups, I think I have an exponential backoff arrangement sorted out.
The system no longer looks at the delta before speculatively starting the pump. However, it should
wait successively longer between attempts if the system isn't producing.

However, the complication is that today's been sunny enough that in the meantime, the tank hit
its max temp. We actually appear to have overshot a little while faffing with the script, but
it's now at 55.8C. There's a shower coming up soon, so we'll see how the system handles hot water
consumption at the top end and whether it'll start the pump up again.

3:05pm: tank still at 55.8C. As before, return is nowhere near tank temp, at nearly 2C lower.
starting shower.

3:07pm: interestingly, the return temp has dropped faster then the tank. Now at 55.7C, pump
still off as expected.

3:08pm: temperature dropped to 55.6C, system restarted as expected.

Found a goof in the new `pump_off_wait_adjust()` function that adjusts the pump off delay time.
There was a sign error in the check to see if the reduced delay is below the minimum, now fixed.
Temperatures continue to decay as waster is still being used, but the delta is fairly steady, and
the pump is being left on as expected.

3:18pm: shower off. Time to see if the system still has capacity at this time of day.

3:25pm: looks like it does. Bottomed out at 50.5C, delta grew significantly when water was
turned off, and took a few minutes to fight the inertia. Tank now climbing again, fairly rapidly too.

3:35pm: Looks like the self-shading hypothesis from yesterday was wrong? The dropoff and lack
of recovery yesterday might be this same behaviour where the return temps no longer follow a hot
panel if the tank is also warm. That was at around 3:25 yesterday, and we're now 10 minutes past
that and the panel is still producing a 2C delta above the tank.

3:45pm: still heating at a significant rate (40-60 sec per tenth of a degree) near 54C in the tank,
so the theory of the panel shading itself yesterday is definitely false. Hitting the temperature limit
again today looks possible before we run out of daylight.

4:15pm: tank now at 55.3C. Still heating, rate gradually falling though, with the delta down to a little over 1C.

4:30pm: at limit again (note: 55.7C is _not_ 135F). Pump is now bouncing on and off every 2 minutes. Not sure if that's desirable or not. I'll let it slide for now, but this reinforces the need for some sort of hysteresis at the hot end.

There also appears to be a problem with passing through the initial tank wait to turning the pump off again where the wait period is being reset. The trace looks like:
    TEST: ----- Runing state machine @ 1654051363
    TEST: tank/return/delta temps: 55.7 / 59.1 / 3.4 C.
    + '[' 1 = 1 ']'
    + state_new=heating
    + echo 'logonly: Processing state '\''heating'\'''
    logonly: Processing state 'heating'
    + case "$state" in
    + state_handler_tank_heating
    + tank_hot
    ++ calc '55.7 >= 55.7'
    ++ local digits=
    ++ '[' '' ']'
    ++ digits=0
    ++ awk 'BEGIN { printf( "%.0f", 55.7 >= 55.7 ) }'
    + '[' 1 = 1 ']'
    + echo 'TEST: Tank hot! (55.7 >= 55.7'
    TEST: Tank hot! (55.7 >= 55.7
    + return 0
    + echo 'logonly: Tank is at target temperature. Stopping pump.'
    logonly: Tank is at target temperature. Stopping pump.
    + state_new=pumpstop
    + panel_cool_reps=0
    + pump_off_wait_adjust reset
    + local INC_MULT=2
    + local DEC_STEP=120
    ++ date +%s
    + local now=1654051363
    + local time_since_last_adj=10
    + case "$1" in
    + pump_off_wait=120
    + pump_off_adj_time=1654051363
    + echo ': pump off wait reset to 120 sec @ 1654051363.'
    : pump off wait reset to 120 sec @ 1654051363.
    + return
    + '[' pumpstop '!=' heating ']'
    + echo 'logonly:    State transition '\''heating'\'' -> '\''pumpstop'\'''
    logonly:    State transition 'heating' -> 'pumpstop'



## 30-May-2022

Sunny day today, but not happy about this morning's startup. Delta temp was 6C at 8:30, but
hot water in kitchen was on, so when pump turned on, the temperature plummeted and turned
off about 10 mins later. As soon as the pump turned off, the delta skyrocketed past 9C while
waiting for the standby period. Feels like a lot of time was wasted.

Given the point of the wait period is to try to let the temperatures sort themselves out to
try to figure out if there's hot water available, a fixed 15-minute wait here might not make
a tonne of sense.

Another thing that might need looking at again is the startup after init. When the tank is cold,
waiting to hit 40C on the return before starting looks like it'll wait too long before starting.
Going to rethink things.

A little after 15:20, the return temperature fell off a cliff. I'm assuming that this was
because the panel self-shaded itself later in the afternoon, but I'll have to check the
sensor. It's still following the tank temperature, more or less, so it's not completely
shot.

As a result, the system shut down and didn't start up again. I figured it was on target to
hit the maximum temperature today, but it wasn't to be, I guess.

Still, not a bad day; we got 5 free showers out of it during the course of the day, and
at the time of writing (around 9pm) is still over 41C.

## 29-May-2022

Today has been quite overcast. The system turned on at 8:30am as expected and has managed to
heat by well over 10C despite the clouds. It's turned off 4-5 times now and the wait state after
turning the pump off seems to be working; there were what look like near minimum-duration
shutdowns at about 10:15 and 11:!0.

  http://raspberrypi/cgi-bin/graphss.cgi?start=Sun+May+29+8%3A48%3A5+HST+2022&end=Sun+May+29+12%3A51%3A5+HST+2022&graph1=water_heater_temps&graph2=water_heater_temp_delta

I might have to reconsider the startup criteria for the temperature delta. A shower
plus more cloud a bit before 4:30pm resulted in stopping the pump, but after the 15-minute
wait the pump was started again and stopped again more or less straight after. This is
sort of how the panel temperature check is supposed to work where the pump is turned on and
the temperature is checked for a few cycles before deciding whether the water up top is hot.
However, it looked a bit optimistic - there was only a half-degree delta when it decided to
turn the pump back on, and it didn't last.

  http://raspberrypi/cgi-bin/graphss.cgi?start=Sun+May+29+16%3A8%3A27+HST+2022&end=Sun+May+29+17%3A8%3A27+HST+2022&graph1=water_heater_temps&graph2=water_heater_temp_delta

Might want some hysteresis in there increasing with tank temperature so that we're not
running the pump when there's little hope of warming up.

Same thing again near 5pm, 15 minutes later. It might be hurting the water temps some,
though again this is also around the time where the tank took in cold water because of a shower.
Anyway, we're past the 5pm shutoff time, so I'm not going to mess with it today.

Going to try a brief manual pump on experiment. There's the tiniest hint of sun, even
though it's 5:@0pm. I want to see what happens.

Yeah, naw. Might be doable if there's not much cloud, but the temperature delta just collapsed
as soon as I turned the pump on. Pump's off for the rest of the day.

## 28-May-2022 

First "full" day of testing, where the system should be ready to turn itself on in the
morning. The major tests today will be:
  * Can the tank hit the maximum temp?
  * Will we see any periods where things cloud over and the system turns off as expected?

Checked in a few small tweaks ahead of running today:
  * Pulled start time in to 8:30am. We have capacity after 8am at this time of the
    year to get a bit of work done early on. A 1 deg difference when the tank is cold heats
    things way more quickly than at the hot end.
  * Moved some of the major settings from the control script to the config file. The max
    tank temp is now common between the control and graph scripts.
  * Added the control loop state to statserv, now displayed on the graph page in top right.

I also want to add a short status string from the control loop so I can look at the graphs
page and get an idea of what's going on, but that'll come later. Other things I might
want to sort out would be a control to change the maximum temperature on the fly (not sure
if that's a great idea?) and the ability to manually turn off the pump and have the control
loop respect that. Those are also longer-term.

Anyway, 8:30am rolled around, and the system kicked off as expected. There's a bit of sun
first thing this morning, and the panel is making a delta of just over 1C, so the water's
warming up already, nearly 2C already in 20 minutes. Every bit is worthwhile, especially as
there will now be people at home for the summer that might use hot water beyond showering.

Just before 9am, and we're up 3.3C now even though it's not looking amazingly sunny. There's a
thin layer of cloud almost everywhere at the moment. Definitely worth the earlier start.

9:50: Off the phone with mum, and we're now up nearly 7C since turning the pump on. Delta
is reasonably level at about 1.5C with peaks either side, and the system is plodding along
at a bit over 40C in the tank.

10:15(ish): started the dishwasher. Not sure if it just takes warm water from the tank
or whatever it does. This coincided with a bit of a cloudy period, so temps levelled off
for a bit, now slowly climbing again.

15:28: clouded over, first successful test of turning the pump off due to insufficient
delta. However, it botched the transition after turning the pump off. Ended up setting
a blank state, which then caused an init.

## 27-May-2022 

Got the bulk of the state machine put together last night, and started testing this
morning. First kinda-working version turned on a little after 10am.

Pump is currently on and temperatures are being monitored, but today's partly cloudy
and it's been slow going. It's been crawling for about an hour now (11:45) with the
return about 7-8 tenths above the tank, which is enough to continue to heat the tank,
but it's oh so slow. Picking up pace again with a patch of lighter clouds, but it's
still not fantastic.

A bit past 1:30pm, and it's still crawling up. It started getting a bit sunnier as
I took a quicj shower, and the delta between the tank and return has grown, speeding
things up a bit. Even with all the cloud, we're now at 45C, which is a little
surprising; the system can produce warm water without a huge amount of sun, though
it'll be interesting to see if it can make it to the cutoff before evening.

1:50, and we're now passing 46.4C. Rate is currently about a tenth of a degree
every 40-50 sec or so. Delta has been 4C at times, but now clouding over a bit again.

Added the click-to-centre feature from the GPC graphs. Main sticking point was that
'date' has a different (probably more consistent) default format string on ubuntu/debian
to what we usually saw on Sidious, so had to tweak the script to keep the field ordering
consistent. Also dropped to two graphs at a time, laid one on top of the other.

Added temperature delta graph. Might be interesting to see long-term trends, but 4C
while heating seems to be roughly the limit when the sun is unobstructed and it's going
as hard as it can.

Interestingly, the delta graph seems to show the waning effectiveness of the system
as we get later in the day. We have a period of fairly consistent sunshine starting
at about 3:10pm, and the graph shows a gradually decreasing delta in temperatures.
How much of this is due to the sun gradually going down and how much is due to the
tank temperature coming up and approaching the overall limit of the system, I don't know.

  http://192.168.0.236/cgi-bin/graphss.cgi?start=Fri+May+27+14%3A41%3A34+HST+2022&end=Fri+May+27+15%3A41%3A34+HST+2022&graph1=water_heater_temps&graph2=water_heater_temp_delta

Still waiting on the point where the script takes the decision to turn the pump
off and how the script will respond after that.

About 3:42pm. The temperature delta just fell off a cliff all of a sudden. The delta
went negative, and the script attempted a transition to stopping the pump, but it went
a bit wrong; the tank heating state handler is rubbish. It stopped the pump, but didn't
transfer out of the state.

On the bright side, the shaded area on the graph showing the pump stopped worked, so there's that.

  http://192.168.0.236/cgi-bin/graphss.cgi?start=Fri+May+27+15%3A15%3A28+HST+2022&end=Fri+May+27+16%3A15%3A28+HST+2022&graph1=water_heater_temps&graph2=water_heater_temp_delta

Fixed (hopefully) and restarted at 3:55. This will also engage the rep counter I was working
on to make sure this doesn't happen again; the script should now need 6 sequential passes
where the delta is below zero before stopping the pump.

4:20pm: panel output is dropping again. Delta is fluctuating, dropped to well under a
degree at one point. Still slowly making hot water, though, so it's still worth running
the system even at this time of day. Waiting to see what happens.

4:40pm: still waiting, delta is stubbornly hanging in at around a degree. Still made
another few tenths in the process, though it's not going to get anywhere near the limit
today, partly with the clouds in the morning and partly with the later start. Trend is
still down, but at this rate, we'll be testing the 5pm cutoff before we hit the temperature
shutdown. That needs testing too, but I'd rather see the thermal test happen first.

4:55pm: come on already. Still hanging in there at about 0.6C. Give me a test case already!

4:59pm: yup, not getting to test this today. Going to sleep in less than a minute. Might be
worth bumping the evening limit out to 5:30pm or so to make sure it squeezes the last dregs out
of the system.

5:00pm: looks like the evening turnoff works. Pump turned off at 7 seconds past, and it's
now sitting in the waitday state. The transition out looks good:

    ----- Runing state machine @ 1653706806
    + state_check_daytime_over
    + case "$state" in
    + daytime
    ++ date +%s
    + local now=1653706806
    ++ date -d '9 am' +%s
    + local begin=1653678000
    ++ date -d '5 pm' +%s
    + local end=1653706800
    + '[' 1653706806 -lt 1653678000 ']'
    + '[' 1653706806 -gt 1653706800 ']'
    + return 1
    + echo 'Daylight has ended while in '\''heating'\'' state.'
    Daylight has ended while in 'heating' state.
    + state=sleepytime
    + return 0
    + '[' 1 = 1 ']'
    + state_new=sleepytime
    + echo 'logonly: Processing state '\''sleepytime'\'''
    logonly: Processing state 'sleepytime'
    + case "$state" in
    + state_handler_daytime_end
    + echo 'Daytime done. Turning off pump, waiting for tomorrow.'
    Daytime done. Turning off pump, waiting for tomorrow.
    + pump_control off
    + local new_state=off
    + local status=
    + case "$new_state" in
    + true
    + water_pump off
    + status=0
    + '[' 0 -ne 0 ']'
    + pump_state=off
    + state_new=waitday
    + '[' waitday '!=' sleepytime ']'
    + echo 'logonly:    State transition '\''sleepytime'\'' -> '\''waitday'\'''
    logonly:    State transition 'sleepytime' -> 'waitday'
    + state=waitday
    + '[' 1 = 1 ']'
    + state_new=waitday
    + echo 'logonly: Processing state '\''waitday'\'''
    logonly: Processing state 'waitday'
    + case "$state" in
    + state_handler_wait_for_daytime
    + daytime
    ++ date +%s
    + local now=1653706807
    ++ date -d '9 am' +%s
    + local begin=1653678000
    ++ date -d '5 pm' +%s
    + local end=1653706800
    + '[' 1653706807 -lt 1653678000 ']'
    + '[' 1653706807 -gt 1653706800 ']'
    + return 1
    + return
    + '[' waitday '!=' waitday ']'
    + running=0
    + '[' 0 = 1 ']'
    + set +x
    TEST: sleeping 6.31 sec until 1653706814

So, off to bed until tomorrow. final temp achieved is about 52.7C or so. Fell off a tenth or so
after the pump was turned off.

  http://192.168.0.236/cgi-bin/graphss.cgi?start=Fri+May+27+09%3A00%3A00+HST+2022&plot=+Apply+&end=Fri+May+27+17%3A27%3A00+HST+2022&graph1=water_heater_temps&graph2=water_heater_temp_delta

## 2022-May-26

A couple more pieces of information:
  * The tank power was on all night, but the tank sensor was showing only 31.5C come
    this morning. Despite that, the water at the kitchen tap felt hot. Does this tank
    not heat water electrically for storage?
  * The kasa plug is still completely missing from the network. Not regretting ditching
    it at all.

I tried turning on the pump briefly early this morning to see what would happen. At 7:45am there doesn't appear to be enough solar heating to accomplish much:

    1653587006 elapsed=80437 Ttank=28.2 Tpipe=30.6 Tpump=29.4 Rtank=8706 Rpipe=7844 Rpump=8255 Vtank=2.327 Vpipe=2.198 Vpump=2.261
    1653587017 elapsed=80448 Ttank=28.2 Tpipe=30.4 Tpump=29.5 Rtank=8706 Rpipe=7921 Rpump=8242 Vtank=2.327 Vpipe=2.210 Vpump=2.259
    1653587027 elapsed=80458 Ttank=28.2 Tpipe=30.2 Tpump=29.6 Rtank=8706 Rpipe=7973 Rpump=8195 Vtank=2.327 Vpipe=2.218 Vpump=2.252
    1653587037 elapsed=80468 Ttank=28.2 Tpipe=29.7 Tpump=29.6 Rtank=8699 Rpipe=8169 Rpump=8188 Vtank=2.326 Vpipe=2.248 Vpump=2.251
    1653587048 elapsed=80479 Ttank=28.2 Tpipe=29.2 Tpump=29.7 Rtank=8699 Rpipe=8322 Rpump=8149 Vtank=2.326 Vpipe=2.271 Vpump=2.245
    1653587058 elapsed=80489 Ttank=28.2 Tpipe=29.0 Tpump=29.8 Rtank=8692 Rpipe=8396 Rpump=8129 Vtank=2.325 Vpipe=2.282 Vpump=2.242
    1653587068 elapsed=80499 Ttank=28.2 Tpipe=28.9 Tpump=29.8 Rtank=8692 Rpipe=8437 Rpump=8129 Vtank=2.325 Vpipe=2.288 Vpump=2.242
    1653587079 elapsed=80510 Ttank=28.2 Tpipe=28.9 Tpump=29.8 Rtank=8685 Rpipe=8450 Rpump=8123 Vtank=2.324 Vpipe=2.290 Vpump=2.241
    1653587089 elapsed=80520 Ttank=28.3 Tpipe=29.0 Tpump=30.2 Rtank=8678 Rpipe=8423 Rpump=7999 Vtank=2.323 Vpipe=2.286 Vpump=2.222
    1653587099 elapsed=80530 Ttank=28.3 Tpipe=29.1 Tpump=30.8 Rtank=8678 Rpipe=8382 Rpump=7781 Vtank=2.323 Vpipe=2.280 Vpump=2.188

The return pipe temp dropped significantly, and there's no big jump in temperature
as there was yesterday morning. That's also decent data for determining how to start.

With the pump off, there may also be a clue in the morning data that can tell us
when the earliest time would be to turn the pump on. Even with the pump off, the panel
heats the water all the way down to the return fitting.

Even though it's partly cloudy today, starting at around 7:48am the return temperature
started climbing quite quickly. Cutting a bunch of lines out of the log to show data
every couple of minutes, we see:

    1653587326 elapsed=80757 Ttank=28.5 Tpipe=30.0 Tpump=34.8 Rtank=8601 Rpipe=8070 Rpump=6578 Vtank=2.312 Vpipe=2.233 Vpump=1.984
    1653587449 elapsed=80880 Ttank=28.5 Tpipe=32.2 Tpump=34.9 Rtank=8587 Rpipe=7337 Rpump=6562 Vtank=2.310 Vpipe=2.116 Vpump=1.981
    1653587573 elapsed=81004 Ttank=28.5 Tpipe=35.5 Tpump=34.6 Rtank=8580 Rpipe=6393 Rpump=6633 Vtank=2.309 Vpipe=1.950 Vpump=1.994
    1653587696 elapsed=81127 Ttank=28.5 Tpipe=39.1 Tpump=34.5 Rtank=8574 Rpipe=5528 Rpump=6672 Vtank=2.308 Vpipe=1.780 Vpump=2.001
    1653587819 elapsed=81250 Ttank=28.5 Tpipe=42.4 Tpump=33.9 Rtank=8574 Rpipe=4846 Rpump=6841 Vtank=2.308 Vpipe=1.632 Vpump=2.031
    1653587943 elapsed=81374 Ttank=28.5 Tpipe=44.5 Tpump=33.2 Rtank=8574 Rpipe=4463 Rpump=7036 Vtank=2.308 Vpipe=1.543 Vpump=2.065

Whether it's worth trying to be that smart about when to turn the system on first thing
in the morning, I don't know. Something to keep in mind.

By 8am, there seems to be just about enough heat from the sun to start warming the tank.
However, this is partly cloudy morning, so it hasn't been that quick. Maybe the detection
for the return pipe temperature as a separate state in the morning might be worth
considering after all, as a fixed start time won't apply to the whole year. This would be
so much easier with a working sensor on the panel...

So far, this morning has been pretty slow. The return temperature has been measuring
0.7C above the tank temperature (the water in the pipe will be a little warmer) and yet
that's still enough to gradually heat the tank. That's also good information on the
criteria to stop pumping during the day.

Graphs are now up:

  http://192.168.0.236/cgi-bin/graphss.cgi?start=12+hours+ago&graph1=water_heater_temps&graph2=none&graph3=none&graph4=none

While it was cloudier in the beginning of the morning, it's very clear this afternoon,
and the temperature is still rising significantly. It's 2:45pm, and it's already 57.2C.
I'll let it run a bit longer, but it does look like the system has a bit more capacity
on really sunny summer days.

I'll let it run until the 4pm cutoff, acknowledging that we'll be overshooting the
135F mark by quite a bit. That'll let me test a few things, and I can pull temps back
down by running some hot water for a bit.

Yeah, we're going to blow well past 135. It's at 57.7 right now (2:50pm):

  http://192.168.0.236/cgi-bin/graphss.cgi?start=12+hours+ago&end=now&graph1=water_heater_temps&graph2=none&panright=+Pan+Right+-%3E+&graph3=none&graph4=none

I'll probably be turning it off once I get Kamali'o. I just wish the wifi plugs were
working properly...even the one on the stereo has gone awol.

Turned off at 3:25pm. Temp hit 59.2, which is 138F. I figure we had at least another
hour of enough sunlight left to continue heating, so the system seems about right, with
enough capacity to completely heat the tank in summer, and a little extra for spring/autumn.
I'll bet that it can't quite keep up in "winter", but there are more cloudy days then
anyway.

Yeah, scary stuff. Running the kitchen tap into a hydroflash cup for a couple of
minutes, I managed to get the meat thermometer to read 140F, and the water was steaming
(the AC is on, so humidity is down). Once control is established, I definitely can't
let the water get that hot.

Ran the kitchen tap for a good while, got tank down to about 50C by 4pm. Running the
pump now to test what happens later in the evening; system is still making hot water
near 5pm.

Also got the wifi plugs working again. They really don't like "BSS transition" turned
on in the unifi settings. Going to start working on changes needed to do control.

With the pump running, the system effectively stopped heating at about 5:15, when the
return temperature fell to the same level as the tank. That'll be the plan for turning
off the pump for now.

## 2022-May-25

Soldered up the ADC board last night for 5 channels. Chan 1 is currently busted.
Wired three of the little ebay thermistors to extension cables.

Wired up 4 channels as follows:
  * 0: tank
  * 2: pipe without pump (blue wire)
  * 3: pipe with pump (green wire)
  * 4: spare sensor (white wire)

Wrote an initial `~/bin/voltage_monitor.sh` script that takes ADC measurements every
10 sec or so and dumps them to stdout. Initial measurements look like:

    1653506569 elapsed=9 tank=2.328 pipe=1.857 pump=2.318
    1653506579 elapsed=19 tank=2.328 pipe=1.857 pump=2.326
    1653506588 elapsed=28 tank=2.328 pipe=1.931 pump=2.321
    1653506598 elapsed=38 tank=2.327 pipe=2.010 pump=2.319

Turned on the pump around that time. We get:

    1653506608 elapsed=48 tank=2.327 pipe=1.314 pump=2.313
    1653506618 elapsed=58 tank=2.327 pipe=1.108 pump=2.316
    1653506628 elapsed=68 tank=2.327 pipe=1.133 pump=2.316
    1653506637 elapsed=77 tank=2.326 pipe=1.368 pump=2.315
    1653506647 elapsed=87 tank=2.322 pipe=1.667 pump=2.321
    1653506657 elapsed=97 tank=2.318 pipe=1.877 pump=2.317
    1653506667 elapsed=107 tank=2.313 pipe=1.997 pump=2.314
    1653506677 elapsed=117 tank=2.309 pipe=2.065 pump=2.318
    1653506687 elapsed=127 tank=2.303 pipe=2.104 pump=2.315
    1653506696 elapsed=136 tank=2.299 pipe=2.120 pump=2.318
    1653506706 elapsed=146 tank=2.294 pipe=2.126 pump=2.319
    1653506716 elapsed=156 tank=2.289 pipe=2.128 pump=2.313
    1653506726 elapsed=166 tank=2.285 pipe=2.127 pump=2.313
    1653506736 elapsed=176 tank=2.281 pipe=2.126 pump=2.313
    1653506745 elapsed=185 tank=2.277 pipe=2.124 pump=2.310
    1653506755 elapsed=195 tank=2.273 pipe=2.124 pump=2.309

At first I thought the 'pipe' channel was busted as it varied massively.
Thinking about it, I think I get it.

'pipe' is the return from the roof panel back to the tank. When we
start the pump, the voltage plummets as the thermistor's
resistor falls off a cliff. However, this is real.

Doodling some Ohm's law on a bit of paper, we get a voltage->resistance
conversion for 'Vadc' as follows:

    R = (10000 * Vadc) / (5 - Vadc)

The lowest value recorded is 2846 Ohms, which our python thermistor
thingy above reads as a little over 56C.

I think what happens is that we get an initial slug of water through the
pipe that had been sitting stagnant as the sun came up. It's really hot,
and the pipe fitting's temperature skyrockets. As we pump water through
the system, this displaces the really hot water through the panel, and the
temperature of the water coming back down falls.

The other observation is that the temperature at this fitting is elevated
before the pump is started. We might have a case where heat is escaping
the water in the tank and travelling up this line.

Anyway, I think we can make a few observations here:
  * If the pump has been off long enough, we can get a feel for whether the
    panel can heat water very quickly. We don't have to pump for minutes
    and potentially waste gallons of water.
  * With the pump on and the tank water comparatively cool, we see that the
    return pipe fitting is hotter than the tank temperature. The system has
    been running for less than an hour now, so I don't have any indication of
    how long this lasts.
  * The sensor below the pump doesn't seem that useful. It does show a
    temperature rise, but the indicated temperature is always below the tank
    temp (understandable as it's on a fitting being heated by tank water) and
    it's comparatively noisy. I don't know if there's anything we can derive
    from this. Maybe on the wrong channel?
  * Switched to A/D channel 4 for pump. Now showing significantly above ambient,
    about 1.5C below the return.

Also, the 2.5V limit on the A/D converters might be a right bastard at some point
in the future. The current voltage divider gives us the ability to measure down
to about 25C. Below that, and the thermistor will read more than 10k and will
pull the midpoint of the divider above the 2.5V limit.

This isn't a problem in summer, but I'm worried about the ability to read back
from the system in winter.

Maybe run the 5V rail from the divider through a diode to drop the voltage?
Even 0.6V across the diode would open up the range to about 20C. Or, I could
look for a 3.3V buck converter that I might be able to stick on another
breadboard section. Supplying the divider at 3.3V would allow for a bottom
end of about 3C, which is perfectly fine for these parts. It would also
reduce the self heating of the thermistors a little at normal temperatures,
though how big a deal that is, I have no clue.

These are cheap:
  * https://smile.amazon.com/whiteeeen-AMS1117-Converter-Regulator-Step-Down/dp/B099VYWT1Y/

Stupidly cheap little boards on ebay:
  * ebay.com/itm/394011123447?
  * https://www.ebay.com/itm/224837322887 (a little over $5 for 5 shipped)

Oh. _DUH_. There's already a 3.3V supply on the Pi's GPIO header. pins 1 and 17
are listed as 3.3V DC power supply pins. I got a bunch of jumper wires to connect
up the relay once it comes in - I can just solder one of those in place of the
little blue wire I ran to the hat's 5V rail.

That's so much simpler. Durrrrrrrrrrrrr.

Another bit of testing: I just took a shower. I copied the last log time 1653520370 then
ran over and turned the shower on, so I figure that the next log line at 1653520380 is
probably the most relevant. I also copied the timestamp 1653520596 after I got out, but
that was after drying off, so I was probably done a minute before that.

The log around that time looks like:

    1653520380 elapsed=13811 Ttank=49.4 Tpipe=52.5 Tpump=51.4 Rtank=3687 Rpipe=3277 Rpump=3416 Vtank=1.347 Vpipe=1.234 Vpump=1.273 
    1653520390 elapsed=13821 Ttank=49.4 Tpipe=52.6 Tpump=51.4 Rtank=3687 Rpipe=3270 Rpump=3419 Vtank=1.347 Vpipe=1.232 Vpump=1.274 
    1653520401 elapsed=13832 Ttank=49.4 Tpipe=52.6 Tpump=50.9 Rtank=3684 Rpipe=3266 Rpump=3481 Vtank=1.346 Vpipe=1.231 Vpump=1.291 
    1653520411 elapsed=13842 Ttank=49.4 Tpipe=52.6 Tpump=50.4 Rtank=3680 Rpipe=3266 Rpump=3546 Vtank=1.345 Vpipe=1.231 Vpump=1.309 
    1653520421 elapsed=13852 Ttank=49.4 Tpipe=52.6 Tpump=50.5 Rtank=3680 Rpipe=3263 Rpump=3535 Vtank=1.345 Vpipe=1.230 Vpump=1.306 
    1653520431 elapsed=13862 Ttank=49.4 Tpipe=52.6 Tpump=50.5 Rtank=3680 Rpipe=3263 Rpump=3535 Vtank=1.345 Vpipe=1.230 Vpump=1.306 
    1653520442 elapsed=13873 Ttank=49.4 Tpipe=52.6 Tpump=50.9 Rtank=3680 Rpipe=3263 Rpump=3488 Vtank=1.345 Vpipe=1.230 Vpump=1.293 
    1653520452 elapsed=13883 Ttank=49.4 Tpipe=52.5 Tpump=50.9 Rtank=3684 Rpipe=3273 Rpump=3477 Vtank=1.346 Vpipe=1.233 Vpump=1.290 
    1653520462 elapsed=13893 Ttank=49.4 Tpipe=52.3 Tpump=50.8 Rtank=3684 Rpipe=3298 Rpump=3495 Vtank=1.346 Vpipe=1.240 Vpump=1.295 
    1653520473 elapsed=13904 Ttank=49.4 Tpipe=52.2 Tpump=50.6 Rtank=3687 Rpipe=3319 Rpump=3521 Vtank=1.347 Vpipe=1.246 Vpump=1.302 
    1653520483 elapsed=13914 Ttank=49.4 Tpipe=52.1 Tpump=50.6 Rtank=3691 Rpipe=3333 Rpump=3528 Vtank=1.348 Vpipe=1.250 Vpump=1.304 
    1653520493 elapsed=13924 Ttank=49.3 Tpipe=52.1 Tpump=50.6 Rtank=3695 Rpipe=3330 Rpump=3521 Vtank=1.349 Vpipe=1.249 Vpump=1.302 
    1653520504 elapsed=13935 Ttank=49.3 Tpipe=52.1 Tpump=50.6 Rtank=3699 Rpipe=3323 Rpump=3521 Vtank=1.350 Vpipe=1.247 Vpump=1.302 
    1653520514 elapsed=13945 Ttank=49.3 Tpipe=52.1 Tpump=50.6 Rtank=3702 Rpipe=3323 Rpump=3528 Vtank=1.351 Vpipe=1.247 Vpump=1.304 
    1653520524 elapsed=13955 Ttank=49.3 Tpipe=52.1 Tpump=50.4 Rtank=3706 Rpipe=3330 Rpump=3543 Vtank=1.352 Vpipe=1.249 Vpump=1.308 
    1653520534 elapsed=13965 Ttank=49.2 Tpipe=52.1 Tpump=50.5 Rtank=3714 Rpipe=3333 Rpump=3535 Vtank=1.354 Vpipe=1.250 Vpump=1.306 
    1653520545 elapsed=13976 Ttank=49.2 Tpipe=52.0 Tpump=50.2 Rtank=3721 Rpipe=3340 Rpump=3569 Vtank=1.356 Vpipe=1.252 Vpump=1.315 
    1653520555 elapsed=13986 Ttank=49.1 Tpipe=52.0 Tpump=50.1 Rtank=3725 Rpipe=3344 Rpump=3587 Vtank=1.357 Vpipe=1.253 Vpump=1.320 
    1653520565 elapsed=13996 Ttank=49.1 Tpipe=52.0 Tpump=50.2 Rtank=3729 Rpipe=3344 Rpump=3569 Vtank=1.358 Vpipe=1.253 Vpump=1.315 
    1653520576 elapsed=14007 Ttank=49.1 Tpipe=51.9 Tpump=50.3 Rtank=3732 Rpipe=3348 Rpump=3561 Vtank=1.359 Vpipe=1.254 Vpump=1.313 
    1653520586 elapsed=14017 Ttank=49.0 Tpipe=51.9 Tpump=50.3 Rtank=3740 Rpipe=3355 Rpump=3565 Vtank=1.361 Vpipe=1.256 Vpump=1.314 
    1653520596 elapsed=14027 Ttank=49.0 Tpipe=51.8 Tpump=50.4 Rtank=3744 Rpipe=3362 Rpump=3550 Vtank=1.362 Vpipe=1.258 Vpump=1.310 
    1653520607 elapsed=14038 Ttank=49.0 Tpipe=51.7 Tpump=50.4 Rtank=3748 Rpipe=3380 Rpump=3543 Vtank=1.363 Vpipe=1.263 Vpump=1.308 
    1653520617 elapsed=14048 Ttank=48.9 Tpipe=51.6 Tpump=50.3 Rtank=3751 Rpipe=3387 Rpump=3557 Vtank=1.364 Vpipe=1.265 Vpump=1.312 
    1653520627 elapsed=14058 Ttank=48.9 Tpipe=51.6 Tpump=50.4 Rtank=3755 Rpipe=3387 Rpump=3546 Vtank=1.365 Vpipe=1.265 Vpump=1.309 
    1653520637 elapsed=14068 Ttank=48.9 Tpipe=51.6 Tpump=50.5 Rtank=3755 Rpipe=3390 Rpump=3532 Vtank=1.365 Vpipe=1.266 Vpump=1.305 
    1653520648 elapsed=14079 Ttank=48.9 Tpipe=51.6 Tpump=50.6 Rtank=3759 Rpipe=3390 Rpump=3528 Vtank=1.366 Vpipe=1.266 Vpump=1.304 
    1653520658 elapsed=14089 Ttank=48.9 Tpipe=51.6 Tpump=50.7 Rtank=3759 Rpipe=3387 Rpump=3514 Vtank=1.366 Vpipe=1.265 Vpump=1.300 
    1653520668 elapsed=14099 Ttank=48.9 Tpipe=51.6 Tpump=50.7 Rtank=3759 Rpipe=3387 Rpump=3503 Vtank=1.366 Vpipe=1.265 Vpump=1.297 
    1653520679 elapsed=14110 Ttank=48.9 Tpipe=51.7 Tpump=50.8 Rtank=3763 Rpipe=3383 Rpump=3499 Vtank=1.367 Vpipe=1.264 Vpump=1.296 
    1653520689 elapsed=14120 Ttank=48.9 Tpipe=51.7 Tpump=50.8 Rtank=3759 Rpipe=3380 Rpump=3495 Vtank=1.366 Vpipe=1.263 Vpump=1.295 
    1653520699 elapsed=14130 Ttank=48.9 Tpipe=51.7 Tpump=50.9 Rtank=3759 Rpipe=3376 Rpump=3481 Vtank=1.366 Vpipe=1.262 Vpump=1.291 
    1653520710 elapsed=14141 Ttank=48.9 Tpipe=51.8 Tpump=50.9 Rtank=3759 Rpipe=3369 Rpump=3481 Vtank=1.366 Vpipe=1.260 Vpump=1.291 
    1653520720 elapsed=14151 Ttank=48.9 Tpipe=51.8 Tpump=50.9 Rtank=3755 Rpipe=3365 Rpump=3477 Vtank=1.365 Vpipe=1.259 Vpump=1.290 
    1653520730 elapsed=14161 Ttank=48.9 Tpipe=51.9 Tpump=51.0 Rtank=3755 Rpipe=3358 Rpump=3473 Vtank=1.365 Vpipe=1.257 Vpump=1.289 
    1653520740 elapsed=14171 Ttank=48.9 Tpipe=51.9 Tpump=51.0 Rtank=3751 Rpipe=3348 Rpump=3470 Vtank=1.364 Vpipe=1.254 Vpump=1.288 
    1653520751 elapsed=14182 Ttank=48.9 Tpipe=52.0 Tpump=51.0 Rtank=3751 Rpipe=3344 Rpump=3463 Vtank=1.364 Vpipe=1.253 Vpump=1.286 
    1653520761 elapsed=14192 Ttank=49.0 Tpipe=52.0 Tpump=51.1 Rtank=3748 Rpipe=3340 Rpump=3455 Vtank=1.363 Vpipe=1.252 Vpump=1.284

The temperature at the pump dropped within about 30 seconds of starting the shower.
The tank temperature fell a lot more slowly and bottomed out about half a degree down
by the time I was done.

Recovery time looks like it was a little over 7 minutes after the shower was turned off again.

    1653521019 elapsed=14450 Ttank=49.4 Tpipe=52.6 Tpump=51.6 Rtank=3680 Rpipe=3266 Rpump=3390 Vtank=1.345 Vpipe=1.231 Vpump=1.266 
    1653521029 elapsed=14460 Ttank=49.5 Tpipe=52.6 Tpump=51.6 Rtank=3676 Rpipe=3266 Rpump=3394 Vtank=1.344 Vpipe=1.231 Vpump=1.267

I always find it cool when I can do something and see it reflected in the data.

This is also getting to the point where I have to start deciding on a turn off threshold
for the tank temperature. The tank is set to around its lowest a little above 130F
(54.4C - thank you 'murca). I probably want to run the solar heater until it's a bit
above that so that the electric heater doesn't start coming on the instant the timer
throws the switch, and so that it allows the tank temperature to gradually decay without
triggering the electric heater, at least not until shower time in the evening. I need to
get a feel for how well insulated the tank is over the evening.

Today looks like it'll be a good day to test how far we can heat the water before we
give up. The 'pipe' temperature is still about 3C above the tank, so the water coming
back down is still hotter. Both are still rising at around 0.1C/minute, which is about
what we saw first thing in the morning, so it seems like we still have capacity left on
a mostly clear day like today. I'll let the system run until it's up at 55C or so and
see what the delta looks like then.

We're now at shower + 1 hour, and the tank is at 53.2C. The delta between the return and
the tank has dropped to about 2.4C, but everything's still rising, so the solar heater
still has capacity at these temperatures.

    1653523976 elapsed=17407 Ttank=53.3 Tpipe=55.7 Tpump=55.4 Rtank=3186 Rpipe=2913 Rpump=2947 Vtank=1.208 Vpipe=1.128 Vpump=1.13

I'll probably turn the solar heater off once the tank reaches 57-58C or so and see if the
decay rate is obvious. I'd hope that the tank is really well insulated, but I don't know
anything about that just yet.

I just ran the hot tap in the kitchen until it was fully hot into one of the hydroflask
cups and checked it with the meat thermometer, which read 124F (51.1C) interestingly,
blasting the tap for a minute consumed enough water to drop the temperature a couple of
tenths from 53.5 to 53.2. This shows that the tank temperature isn't a million miles off
what gets delivered to the house. The kitchen tap is closest, and so will be the hottest.
I have to check the water out of the showers, etc. once this is all up and running
for real, but I probably don't want to run it much hotter than that.

3pm: tank now showing 55.5C, about 2C "below" the return pipe temperature. Still warming,
but the rate has slowed to a tenth of a degree every 2.5 min or so. Leaving it running to
see if it reaches any sort of equilibrium.

3:20 after picking up Kamali'o: now at 56.4C (133.5F), so still producing hot water. The
rate of increase in the tank is more erratic now; there were a couple of tenths that took
on the order of 4 minutes each time. Interestingly, though, later bumps were much faster,
back at the 2.5 min/tenth rate, and the next took a little over 3 minutes.

It's still going, though, so I'll probably run it for another bit until it hits 57.2C
(135F) and then shut it down. Hell, the wifi plug has a failsafeto turn off at 4pm anyway.

Another observation is that the pipe temperature has remained above the tank measurement
this whole time, so an easy cutoff would be if the pipe ever shows lower than the tank.

3:42pm: 57.3C reached and stable for half a minute. Wanted to turn off pump, but kasa
plug isn't responding either from the app or the kasa linux client. This is *exactly* why
I want to go to a locally-controlled relay; even if the pi were to drop off the network,
it would still be able to poke the GPIO to stop the pump. Still running, waiting for 4pm
shutoff, then I'll go check to make sure it stopped.

3:50pm: Either way, now at 57.5C. A/D converter for the tank is still ticking down,
though quite slowly. It's also jittering back and forth across 1.071-1.072V, which
also suggests the system's nearing its limit, at least for this time of year.

3:59pm: 57.7C. Return pipe now reads 1.0C above the tank. This might be a good threhsold
for diminishing returns, where we might want to turn the water off.

4:00pm: pump should be off. Logged data before and after this point look like:

    1653530392 elapsed=23823 Ttank=57.7 Tpipe=58.7 Tpump=60.1 Rtank=2710 Rpipe=2610 Rpump=2481 Vtank=1.066 Vpipe=1.035 Vpump=0.994 
    1653530402 elapsed=23833 Ttank=57.6 Tpipe=58.7 Tpump=60.1 Rtank=2713 Rpipe=2610 Rpump=2481 Vtank=1.067 Vpipe=1.035 Vpump=0.994

Waiting to see if the data suggests any obvious indication that the pump did actually
turn off. Meanwhile, kasa plug still isn't responding on network.

Yeah, looks like it did; the pipe sensors have dropped fairly quickly:

    1653530413 elapsed=23844 Ttank=57.7 Tpipe=58.6 Tpump=59.9 Rtank=2710 Rpipe=2623 Rpump=2497 Vtank=1.066 Vpipe=1.039 Vpump=0.999 
    1653530423 elapsed=23854 Ttank=57.6 Tpipe=58.3 Tpump=59.7 Rtank=2713 Rpipe=2649 Rpump=2513 Vtank=1.067 Vpipe=1.047 Vpump=1.004 
    1653530433 elapsed=23864 Ttank=57.7 Tpipe=58.1 Tpump=59.6 Rtank=2710 Rpipe=2671 Rpump=2522 Vtank=1.066 Vpipe=1.054 Vpump=1.007 
    1653530444 elapsed=23875 Ttank=57.6 Tpipe=57.9 Tpump=59.5 Rtank=2713 Rpipe=2684 Rpump=2534 Vtank=1.067 Vpipe=1.058 Vpump=1.011 
    1653530454 elapsed=23885 Ttank=57.6 Tpipe=57.8 Tpump=59.4 Rtank=2713 Rpipe=2694 Rpump=2547 Vtank=1.067 Vpipe=1.061 Vpump=1.015 
    1653530464 elapsed=23895 Ttank=57.6 Tpipe=57.8 Tpump=59.3 Rtank=2713 Rpipe=2697 Rpump=2553 Vtank=1.067 Vpipe=1.062 Vpump=1.017 
    1653530475 elapsed=23906 Ttank=57.6 Tpipe=57.8 Tpump=59.3 Rtank=2713 Rpipe=2697 Rpump=2557 Vtank=1.067 Vpipe=1.062 Vpump=1.018 
    1653530485 elapsed=23916 Ttank=57.6 Tpipe=57.7 Tpump=59.3 Rtank=2713 Rpipe=2706 Rpump=2557 Vtank=1.067 Vpipe=1.065 Vpump=1.018 
    1653530495 elapsed=23926 Ttank=57.6 Tpipe=57.6 Tpump=59.2 Rtank=2713 Rpipe=2713 Rpump=2560 Vtank=1.067 Vpipe=1.067 Vpump=1.019 
    1653530506 elapsed=23937 Ttank=57.6 Tpipe=57.6 Tpump=59.2 Rtank=2713 Rpipe=2719 Rpump=2566 Vtank=1.067 Vpipe=1.069 Vpump=1.021 
    1653530516 elapsed=23947 Ttank=57.6 Tpipe=57.5 Tpump=59.2 Rtank=2713 Rpipe=2723 Rpump=2566 Vtank=1.067 Vpipe=1.070 Vpump=1.021 
    1653530526 elapsed=23957 Ttank=57.6 Tpipe=57.5 Tpump=59.1 Rtank=2713 Rpipe=2729 Rpump=2569 Vtank=1.067 Vpipe=1.072 Vpump=1.022 
    1653530537 elapsed=23968 Ttank=57.6 Tpipe=57.4 Tpump=59.1 Rtank=2713 Rpipe=2736 Rpump=2575 Vtank=1.067 Vpipe=1.074 Vpump=1.024 
    1653530547 elapsed=23978 Ttank=57.6 Tpipe=57.4 Tpump=59.0 Rtank=2713 Rpipe=2739 Rpump=2582 Vtank=1.067 Vpipe=1.075 Vpump=1.026

Tank is at 57.6C at > 1653530444. We'll see how long it takes for this to drop. It's
inevitable (damn you, thermodynamics!) but hopefully it's slow.

Yeah, pretty slow. First hint of 57.5C appeared at > 1653531207. That's nearly 13 minutes
to drop a tenth of a degree, or less than a degree every 2 hours. That's pretty well
insulated. Depending on what the log looks like overnight, it might be worth reconsidering
the two pairs of on/off points on the timer per day, dropping back to turning off in
the morning and on in the evening.

5:50pm: one last entry for today. Tank now at 56,9C at > 1653537071, 5669 sec alapsed.
Nearly 1.6 hours in, and it's dropped 0.8C. These things are really well insulated.