## API Documentation

* [Functions](https://github.com/otacke/h5p-timer/wiki/API-documentation#functions)
  * [Configuration and setup](https://github.com/otacke/h5p-timer/wiki/API-documentation#configuration-and-setup)
  * [Interactions](https://github.com/otacke/h5p-timer/wiki/API-documentation#interactions)
  * [Information](https://github.com/otacke/h5p-timer/wiki/API-documentation#information)
  * [Notifications](https://github.com/otacke/h5p-timer/wiki/API-documentation#notifications)
  * [Utility Functions](https://github.com/otacke/h5p-timer/wiki/API-documentation#utility-functions)
* [Events](https://github.com/otacke/h5p-timer/wiki/API-documentation#events)

***

### Functions

#### Configuration and setup
**`Timer():Timer`**

Creates a Timer with three different counters.

There's an optional `interval` paramter that is set to 10 milliseconds (`Timer.DEFAULT_INTERVAL`) by default. It indicates the interval for updating the counters.

*Examples*
- `myTimer = H5P.Timer();` will create a timer that uses the internal default update interval of 10 milliseconds.
- `myTimer = H5P.Timer(100);` will create a timer that uses an internal update interval of 100 milliseconds.


**`setMode(direction:Number):Void`**

Sets the mode or direction for the clock counter. Possible values for the `direction` parameter are:

- -1 (`H5P.Timer.BACKWARD`)
- 1 (`H5P.Timer.FORWARD`)

*Examples*
- `myTimer.setMode(H5P.Timer.BACKWARD);` can be used to set up a countdown than runs backwards or even for changing the direction while the timer is running.
- `myTimer.setMode(H5P.Timer.FORWARD);` can be used to change the direction of the timer if it had been changed to backwards before.

**`setClockTime(time:String|Number):Void`**
    
Sets the clock counter to a particular position. For example, this can be used to setup a countdown. Setting the clock is also possible while the timer is playing. This could e.g. be used for giving a time bonus to a player or something similar.
  
The `time` parameter can either be milliseconds or a timecode.

*Examples*
- `myTimer.setClockTime('1:30');` will set the clock counter to 1 minute and 30 seconds.*
- `myTimer.setClockTime('1:23:45.6');` will set the clock counter to 1 hour, 23 minutes, 45 seconds and 6 tenth of seconds.
- `myTimer.setClockTime(123456);` will set the clock counter 123456 milliseconds which equal 2 minutes, 3 seconds and 5 tenth of seconds (the 456 milliseconds will be rounded).

***

#### Interactions
**`play():Void`**

Starts all counters or restarts clock counter and playing counter them after being paused. The event `play` will be dispatched.

*Example*
- `myTimer.play();` will start to play the timer.


**`pause():Void`**

Pauses clock counter and playing counter. The event `pause` will be dispatched.

*Example*
- `myTimer.pause();` will pause the clock counter and the playing counter. The timer or the running counter will still be active though.


**`stop():Void`**

Stops all counters including the running counter. The event `stop` will be dispatched.

*Example*
- `myTimer.stop();` will stop all counters.


**`reset():Void`**

Resets all counters to their default values and removes all notifications. The timer's mode/direction will not be changed though. The event `reset` will be dispatched.

*Example*
- `myTimer.reset();` will set all counters to 0 and remove all notifications.

***

#### Information
**`getStatus():Number`**

Gets the current status of the timer. The return value can be:

- 0 (`H5P.Timer.STOPPED`)
- 1 (`H5P.Timer.RUNNING`)
- 2 (`H5P.Timer.PAUSED`)

*Example*
- `console.log(myTimer.getStatus());` will get the status of the timer and show 0, 1 or 2 in the console.


**`getMode():Number`**

Get the current mode that the timer is set to. Return value can be:

- -1 (`H5P.Timer.BACKWARD`)
- 1 (`H5P.Timer.FORWARD`)

*Example*
- `console.log(myTimer.getMode());` will get the mode of the timer and show -1 or 1 in the console.


**`getTime():Number`**
Get the current time in milliseconds that is on a counter. By default, the time on the clock counter will be returned. An optional parameter `type` can be given to specify the counter. It accepts:

- 0 (`H5P.Timer.TYPE_CLOCK`)
- 1 (`H5P.Timer.TYPE_PLAYING`)
- 2 (`H5P.Timer.TYPE_RUNNING`)

If the parameter `type` is not an integer, `undefined` will be returned.

*Examples*
- `console.log(getTime());` will output the current time on the clock counter.
- `console.log(getTime(H5P.Timer.TYPE_RUNNING));` will output the current time on the running counter.
- `console.log(getTime(1));` will output the current time on the playing counter (although you'd better not use integers as parameters but the constants instead).

***

#### Notifications
**`notify (params:String|Object, callback:Function)`**

Make the timer trigger a callback function at a certain point in time or in intervals on a counter of your choice. It will return a unique id to identify the notification later if necessary.

The function expects:
- `params` to be an object containing detailed parameters or a string pointing to a default.
- `callback` the callback function to be notified

Valid keys for the parameters are:
- `type` of the counter to trigger the notification (`Timer.TYPE_CLOCK`, `Timer.TYPE_PLAYING` or `Timer.TYPE_RUNNING`). If no `type` is set, `Timer.TYPE_CLOCK` will be used.
- `mode` for the `calltime` that determines if the `calltime` should be considered to be an absolute point in time or a relative point in time starting from the current time (`Timer.NOTIFY_ABSOLUTE` or `Timer.NOTIFY_RELATIVE`). If no `mode` is set, `Timer.NOTIFY_ABSOLUTE` will be used.
- `calltime` setting the time when the notification should be triggered (first). If no `calltime` is set, the current time will be used.
- `repeat` indicating the time interval for repeated triggering in milliseconds or as a timecode. If `repeat` is not set, the notification will only trigger once. The `repeat` interval will never be smaller than the `interval` paramter set when creating the timer.

Valid strings for default notifications are:
- `every_tenth_second` will trigger every tenth second on the clock counter.
- `every_second` will trigger every second on the clock counter.
- `every_minute` will trigger every minute on the clock counter.
- `every_hour` will trigger every hour on the clock counter.

The notification will be triggered if the counter reaches the `calltime`. It will also trigger if the `calltime` lies in the past (if going forward) or in the future (if going backwards). This can be relevant when setting the clock counter manually.

*Examples*
- `id = timer.notify('every_second', function() { console.log('ping'); });` will output *ping* every second that passes on the clock counter right now;
- `id = timer.notify({ "type": H5P.Timer.TYPE_CLOCK, "mode": H5P.Timer.NOTIFY_ABSOLUTE, "repeat": 1000 }, function() { console.log('ping'); });` same as above, but values given explicitely except calltime.
- `id = timer.notify({ "repeat": "1.0" }, function() { console.log('ping'); });` same as above, but using the implicit default values for type, calltime and mode and a timecode instead of milliseconds.
- `id = timer.notify({ "calltime": "2:00" }, playTwoMinuteWarning);` will trigger the function `playTwoMinuteWarning()` at 2:00 on the clock counter.
- `id = timer.notify({ "type": H5P.Timer.TYPE_PLAYING, "calltime": 10000, "mode": H5P.Timer.NOTIFIY_RELATIVE }, function() { console.log('I waited 10 seconds!'); } );` will output *I waited 10 seconds!* after 10 seconds have been played, so pauses and modifications to the clock counter will be taken into account.


**`clearNotification(id:Number)`**

Deletes a notification. The notification is identified by the `id` that was obtained from one of the notification functions.

*Example*
- `clearNotification(5);`will remove the notification with ID 5.

***

#### Utility Functions
**`extractTimeElement(time:String|Number, element:String):Number`**

Retrieves an element from a timecode / time such as the floored total number of days or minutes. Mandatory arguments are `time` in milliseconds or as timecode and the `element` to be retrived (years, month, weeks, days, hours, minutes, seconds, or tenthSeconds).

You can also set an optional parameter `rounded` that is set to false by default. If set to true, you will not get the time element floored, but rounded.

If the function doesn't receive valid parameters, it will return `undefined`.

*Examples*
- `console.log(H5P.Timer.extractTimeElement('1:23:45.6', 'minutes'));`will output 83 (1 hour + 23 minutes).
- `console.log(H5P.Timer.extractTimeElement('1:23:45.6', 'minutes', true));`will output 84 (1 hour + 24 minutes rounded).
- `console.log(H5P.Timer.extractTimeElement('1:23:45.6', 'days'));` will output 0.
- `console.log(H5P.Timer.extractTimeElement(1234567890, 'weeks'));` will output 2.


**`toTimecode(milliSeconds:Number):String`**

Converts milliseconds to timecode. Will return `undefined` if `milliSeconds` is smaller than zero or not even an integer.

*Examples*
- `console.log(H5P.Timer.toTimecode(123456));` will output 02:03.5.
- `console.log(H5P.Timer.toTimecode(123456.1));` will output `undefined`.


**`toMilliseconds(timecode:String):Number`**

Converts a timecode to milliseconds. Will return `undefined` if no valid timecode is given.

*Examples*
- `console.log(H5P.Timer.toMilliseconds('02:03.5'));` will output 123500.
- `console.log(H5P.Timer.toMilliseconds('1:02'));` will output 62000.
- `console.log(H5P.Timer.toMilliseconds('1.9'));` will output 1900.
- `console.log(H5P.Timer.toMilliseconds('123456'));` will output `undefined`.


**`isTimecode(value:String):Boolean`**

Checks whether a given string is a timecode or not and will return `true` or `false`. Will return `undefined` if the given value is not a string.

*Examples*
- `console.log(H5P.Timer.isTimecode('02:03.5'));` will output `true`.
- `console.log(H5P.Timer.isTimecode('1.9'));` will output `true`.
- `console.log(H5P.Timer.isTimecode('87:59:43.9'));` will output `true`.
- `console.log(H5P.Timer.isTimecode('87:01.9'));` will output `false`.
- `console.log(H5P.Timer.isTimecode('123456'));` will output `false`.

***

### Events
**`play`**

Triggered when `play` is called.

**`pause`**

Triggered when `pause` is called.

**`stop`**

Triggered when `stop` is called. This means it is also triggered when the clock counter reaches 0 while counting down.

**`reset`**

Triggered when `reset` is called.