# Fail2Ban Powershell Script for Windows

Designed for Windows 10 and tested with Powershell version 5.1

## Overview
Fail2Ban for windows is a powershell script that generates a deny firewall rule anytime a failed logon attempt appears in the event logs.

Simply run the script with administrator privilege and watch the rules get created.

## TO DO
1. Fix bug, currently the script should be restarted every day, because the clean up causes a mismatch between the Rules and the bad IPAddress cache.

## Example Script output 
![Script Operation](https://github.com/dm3942/Fail2Ban-For-Windows/blob/main/RunFail2Ban-For-Windows.png?raw=true)

## Example of Firewall Rules Created
![Rules Created](https://github.com/dm3942/Fail2Ban-For-Windows/blob/main/RulesCreated.png?raw=true)
