# Challenge 50 Access Log

For this challenge, using a hint hinted that who would need to access the logs, in the ftp tab show legal.md for legal team and support file for support teams

![Hint](../Pic/4-star/50-Hint.png)

So use ffuf to enumerate directory on http://172.10.10.175:8000/support/  and found /logs

![ffuf](../Pic/4-star/50-ffuf.png)

Goes to that path show the logs file

![Logs](../Pic/4-star/50-logs.png)

Result

![Result](../Pic/4-star/50-Result.png)

## Coding challenge

The problem is the url path to log files

![Found code](../Pic/4-star/50_1-Foundcode.png)

Fix by removing it

![Fix](../Pic/4-star/50_1-Fix.png)