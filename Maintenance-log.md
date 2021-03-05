## 2021-03-02 (Roland)
- 12:10 Replaced all svxlink sound files with zero length files in order to prevent spoken announcements of connection/disconnection. (Note that this does not prevent TX keying on those events, it just skips the spoken announcement.)
- 12:36 Commented out all function bodies in Module.tcl and EchoLink.tcl. This appears to have successfully disabled even the PTT and beep.

## 2021-02-28 (discussion with Jaya)
- A friend visited last night and helped lift the duplexer in.
- Jaya cleaned the TX connector.
- The duplexer was returned to its usual location.
- The repeater is working normally again.

## 2021-02-26 (discussion with Jaya)
- Incoming calls can be heard, but no-one can hear transmissions from EchoLink, via the local microphone, or relayed from RX.

## 2021-02-21 (Roland)
- Once again EchoLink was keying TX but no audio was getting through.
- Cleaned both ends of the RigBlaster plus <-> TRX microphone cable and the RBP socket. Nothing changed.
- Cleaned the RBP end of the cable from the Sound Blaster and the socket. This resolved the problem.
- This points to a broader problem with corrosion which may warrant a change in approach to most of the connections here.
- Also cleaned the Sound Blaster end of the cable to the RBP and socket, both ends of the RX -> Sound Blaster cable and both sockets, and the DE-9 plug and socket in the RBP.

## 2021-02-08 (Daniel)
- While checking the cables - it was observed that the flange screw for the TX N-connector was very loose and the whole connector was rattling.
- If this was the case, there is a likelihood that the TX finals was seeing bad SWR while we are not because we're measuring after the connector.
- This was rectified and several other loose fasteners tightened.
- After this, a 25W 100% duty-cycle TX into dummy load test was done and temperatures monitored.
- As expected, the unit would warm up over time and stabilized around the 30-minute mark. While hot to the touch, it was still bearable (didn't bring thermometer). The test continued until 45-minutes without the temperature rising any further and at no point did the current change from the nominal 7A, nor did the TX LED blink.

## 2021-02-07 (Late) (Daniel)
- Just did a test - at 25W high duty-cycle, we were able to keep running the repeater for about 35-minutes with the temperature going from ambient to about 80+ degrees-C in about 25-minutes. After that the temperature seems to stabilize and stays at this temperature for another 10-minutes or so before the power starts cutting back.

## 2021-02-07
- 2m net at 16:00 as usual
- EchoLink users could hear RF audio, could key the repeater, but could not be heard. Hopefully this is just another corroded connector.
- The TX light was flashing, meaning that the TX was lowering its power to protect itself during the net, and Jaya reports that it's too hot to touch.
- I'll arrange a visit in the near future to explore both issues.

## 2021-02-01 20:55
- Daniel realised that although the transmitter is capable of 50W, that's for intermittent use only. It's only rated for 25W at 100% duty cycle, as during a net or ragchew.
- Jaya lowered power to Low 2 (25W)

## 2021-02-01
- Visit by Daniel 9V1ZW to improve reflected power to enable return to normal service. ([write up](https://forum.tsebi.com/viewtopic.php?p=2849&sid=337ad1b59189f6d97dd4a0be90ed7ce7#p2849))

## 2021-01-24 (~2PM)
- Returned repeater and filter cavities to service.
- Observed very clear receive, but transmitter overheating. Left at Low 1 (5W) output power.

## 2021-01-10 (~5PM)
- Removed repeater and filter cavities from service. Delivered to Jeff 9V1AS for testing and recalibration.

## 2021-01-03 (evening)
- Verified during afternoon net that operating at rated power was causing widespread desense problems. Returned to reduced power.

## 2020-12-30 (Jaya, afternoon)
- Returned to rated power

## 2020-12-29 (Jaya, night)
- Varied power several times for testing
- Left at reduced power output

## 2020-12-29 (Visit by Roland 9V1RT and Daniel 9V1ZV during the day)
- Cleaned RIGBlaster end of the cable from the repeater's microphone socket and the socket in the RIGBlaster. This resolved the problem with EchoLink users being unable to transmit reliably and the PTT button on the local microphone having the same problem.
- Cleaned the connector between the rooftop cable and the RG-58 to the cavities.
- Switched back to full power, however we'll need to understand what the actual problem is that gave rise to the decision to lower it.
- Turned the hourly beacon back on.
- Turned the CTCSS check back on.
- While present:
  - Noted that the poorly terminated cables between the cavities and the radio had been ~~replaced with RG58!~~ reterminated. Jaya indicates that Siva, Ogie, and others did so perhaps a year ago. (Update: Roland had incorrectly remembered that there was previously a heavier cable in use. This is not correct, it's been RG-58 since installation because of the limited gap for the cables to get through.)
  - The power supply is still with Ogie for repair.
  - The Icom FR6000 is with Stephan for integration for digital mode gear.
  - Apparently Ogie and others visited at some point and altered the tuning of the cavities (perhaps at the same visit as the cable change?).