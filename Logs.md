# How to log

Generated ROS programs (by default) include `roslog.h`. This extremely simple logging utility is composed of one header and one source file. It provides an API to write logs to the system logger using UDP (appropriate for distributed applications). Logging calls are inserted into the generated code from the executor template.

If you want to be able to read logs, then do the following: 

1. Make a new logger entry: `sudo nano /etc/rsyslog.d/30-ROS.conf`
2. Write the following in the file:

        # Forward logs to a new file called ros.log in /var/log
        if $programname == 'ROS' then /var/log/ros.log

        # After forwarding, simply discard the message
        &~
3. Restart your logging service: `sudo service rsyslog restart`

Now logging is possible! **Warning**: Logs don't clear themselves between executions of ROS programs. So you need to clear the log file. For some reason, *deleting* the file doesn't work right (some logs get lost). Please **truncate** the file to zero to wipe it clean via: `sudo > /var/log/ros.log`. 


***


# How to read logs

I use [plotly](https://plotly.com/) to convert logs into timeline graphs. Because log files are prepended with the system name, time, and some other metadata, it's necessary to strip that off. 

You can use [TaskPlot](https://github.com/Micrified/taskplot), another Go program, to do this. It basically reads in the logs, strips off the leading metadata, and then outputs the processed data with statistical information. That can be read by the Plotly python program and a graph produced.  