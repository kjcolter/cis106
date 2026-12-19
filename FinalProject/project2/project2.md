# Deliverable 2


1. ## What are the server hardware specifications(take screenshot) 
![q1](q1.png)

2. ## What is the Debian Login Screen? (Take screenshot - do not type it!)

![q2](q2.png)

3. ## What is the IP address of your Debian Server Virtual Machine? (type the command and show a screenshot of the commands output)
![q3](q3.png)
`hostname -I`   

4. ## How do you work with the Firewall in Debian? (Type and explain what each command does)

- How do you check if the Firewall is running?
  
  `sudo ufw status`
  
- How do you disable the Firewall?
  
  `sudo ufw disable`

- How do you add Apache to the Firewall?
  
` sudo ufw allow 'Apache' `

5. ## What different commands do we use to work with Apache? (Type and explain what each command does and include a screenshot!)

- What is the command you use to check if Apache is running?

`sudo systemct1 staus apache2 --no-pager`

- What is the command you use to stop Apache?
  
`sudo systemctl stop apache2`

- What is the command you use to restart Apache?

`sudo systemctl restart apache2`

- What is the command used to test Apache configuration?

`sudo apache2ctl configtest`

- What is the command used to check the installed version of Apache?

`apache2 -v`
![5.1](5.1png)
![5.2](5.2png)
- What are some common configuration files for Apache?

- `a2dissite – Disables an Apache website configuration.`
- `systemctl – Used to manage the Apache service. It can start, stop, restart, and check whether Apache is running.`
- `apache2ctl – Checks Apache configuration and provides information about the server.`
  

- Where does Apache store logs?
  
`/var/log/apache2/`

- What are some basic commands we can use to review logs?

 - `ls – Lists the log files.`
 - `cat – Displays the entire contents of a log file.`
 - `grep – Searches a log file for specific words, such as errors.`
 - `tail – Displays the last 20 lines of a log file.`

6. ## What are some common configuration files for Apache?

- The command is:

`ls /etc/apache2/`

7. ## Where does Apache store logs?

- The command is:

`ls /var/log/apache2/`
