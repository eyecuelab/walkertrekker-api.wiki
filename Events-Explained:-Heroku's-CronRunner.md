# 1. Overview
### **The events in walkertreker have a few purposes:**
* Maintain investment in the game
* Collect data from the players <-- necessary since background fetch of data is not up and running yet

### **There are 4 events:** 
Events are **_handled by CronRunner_** and described in **`walkertrekker-api/app/sched`**:
* `walkertrekker-api/sched/endOfDayUpdate.js`
* `walkertrekker-api/sched/randomEvent.js`
* `walkertrekker-api/sched/randomEventResult.js`
* `walkertrekker-api/sched/reduceHunger.js`

# 2. endOfDayUpdate
### **This event has a few purposes:**
* Collect data at the end of day to see who did and did not make it to the safehouse.
* Run functions that set a new step-goal
* If you make it to the safehouse, you're step-goal should increase.
* If you do not make it to the safehouse, you're step-goal should decrease. Also, you are your teammates should suffer reduced health if one or more of your team mates don't make it to the safehouse.
* It appears that you die only if your health hits 0. This should be looked into.
* This happens at 8pm each day. See CronRunner for more information.
* If you make it to the safehouse, you're step
* **We were not able to de an in-depth look into the details of this function, so we suggest you look into it yourself**

# 3. randomEvent & randomEventResult
### **This event has a few purposes:**
* Random Events in particular make the game fun to play!
* CronRunner should send random events based on the difficulty level of the game. This could be check on.
* CronRunner sends out a randomEvent to each player in a campaign. Each player votes, then 15 minutes later CronRunner sends out resultOfRandomEvent, which shows how the group decided to vote (including if no one voted. Under event stats in the campaign summary there is a section for event participation), and updates the campaign/players with the result: this could include increasing/decreasing inventories, health, hunger.
* With the update to Expo SDK 35, iOS now receives push notifications when the app is foregrounded. Previously, iOS would only receive push notifications when app was backgrounded.

# 4. reduceHunger
### **This event has a few purposes:**
* Keeps you on your toes!
* Runs every hour to reduce hunger by 1 point. Hunger is measured out of 100 points. 
* See CronRunner for scheduling.

# 5. CronRunner
CronRunner runs scheduled events throughout the day. It stores a file in the api, and at a specified time, runs the contents of that file. 
**You access CronRunner through Heroku.**

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/heroku-cronrunner.png|alt=heroku-cronrunner]]

**Picutred below is the CronRunner homepage, with all the events listed:**

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/cron-runner.png|alt=cronrunner-home]]

* **Pink Box:** shows the job detail
* **Small Red Box:** hit the edit button to change the frequency of the event
* **Note on testing:** hitting the test button tests that the event runs, but will not actually trigger the event on your phone 

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/CronRunner-job-detail.png|alt=cronrunner-job-detail]]

**Red Box:** Change this value to run events at different times <-- this is how I tested events.

[[https://github.com/eyecuelab/walkertrekker-api/blob/api-doc-pics/cronrunner-edit-job.png|alt=cronrunner-job-edit]]

# 6. A Note on Scripts
**Located at `walkertrekker-api/app/sched/scripts**, these scripts were useful to test push notifications, but do not reflect the complete event code that the actual events contain. 

**For example,** if your run `forceRandomEvent`, the timer will show 400+ minutes on the clock, whereas `randomEvent` sent out by CronRunner always shows the correct 15 mintues.

**To run the scripts,** update necessary information (such as campaign id, event id) and from inside the project folder in terminal run `node <file-path>` where the <file-path> is the path of the file. 

**For example:** `node app/sched/scripts/forceRandomEvent.js`. 
