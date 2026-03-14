# Challenge 39 GDPR Data Erasure

From the challenge Database Schema extract it all table, one of which is the Users table

![Users table](../Pic/3-star/39-userstable.png)

Found chirst email in the database: chris.pike@juice-sh.op

![Chirst](../Pic/3-star/39-Foundchirst.png)

Then do the same thing to find the password

![Password](../Pic/3-star/39-Chirstandpass.png)

After decoding it with MD5 decoder: uss enterprise, but when tried not work, so lets tried sql injection with that email

![Chirst sql](../Pic/3-star/39-Chirstandpass.png)

After login

![Result](../Pic/3-star/39-Result.png)