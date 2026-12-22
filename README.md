# Shed Drafter control

`license.json` switches every installed copy of Shed Drafter on or off.

- Turn off: set `"enabled": false` and commit. Optional: put the text to show in `"message"`.
- Trial end date: set `"expires": "2027-02-28"` (the app works through that whole day).
- `offlineDays`: how long the app keeps working without internet before it must check again.

Running copies pick up a change within about 30 minutes (on start, then every 30 minutes;
GitHub may cache the file for up to 5 minutes).
