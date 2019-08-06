# Explicitly Setting Access and Modification time using -t and -d
Instead of taking the current time-stamp, you can explicitly specify the time using -t and -d options.
* `$ touch -t [[CC]YY]MMDDhhmm[.SS]`

**The following explains the above format:**
* C – Specifies the first two digits of the year
* YY – Specifies the last two digits of the year. If the value of the YY is between 70 and 99, the value of the CC digits is assumed to be 19. If the value of the YY is between 00 and 37, the value of the CC digits is assumed to be 20. It is not possible to set the date beyond January 18, 2038.
* MM – Specifies the month
* DD – Specifies the date
* hh – Specifies the hour
* mm – Specifies the minute
* SS – Specifies the seconds

**For example:**
* `$ touch -a -m -t 203801181205.09 tgs.txt`
* `$ touch -d "2012-10-19 12:12:12.000000000 +0530" tgs.txt`

# Copy the Time-stamp from Another File using -r
* `$ touch a.txt -r tgs.txt`