It is often useful to automate certain tasks. For example, when you have many repositories it is more efficient to have the computer automatically update all of them.

To automate a task, you first have to write a script (e.g., shell, python) that executes the task.

Then you have to schedule the task. In MacOS this works as follows:
1. Create a launch profile list for your task. It will look like an `xml` file:
    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
    <plist version="1.0">
        <dict>
        <key>Label</key>
            <string>updaterepos</string>
        <key>Program</key>
            <string>/Users/johanneswieland/Dropbox/updaterepos.sh</string>
        <key>StartCalendarInterval</key> 
	    <dict>
  	    <key>Hour</key> 
  	    <integer>21</integer> 
	    <key>Minute</key> 
            <integer>0</integer> 
	    </dict>
        </dict>
    </plist>
    ```
    - `Label` is the name of the process.
    - `Program` is the program that will be executed.
    - `StartCalendarInterval` is the time at which the program will be executed. If your computer is asleep during this time, it will execute when it wakes up. If your computer is turned off, it will execute when it next reaches that time.
1. Save the file as `<label>.plist` in `~/Library/LaunchAgents/`, where `<Label>` is the name of the process.
1. To start the process run `launchctl load ~/Library/LaunchAgents/<Label>.plist` followed by `launchctl start <Label>`.
1. You can verify that it runs by typing `launchctl list` and checking that it is in the list. If you have a lot of processes, `launchctl list | grep <Label>` will immediately filter for your process.

For Linux, you can use Cron to similar effect.