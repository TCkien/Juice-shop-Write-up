# Challenge 23 Login MC SafeSearch

Base on the admin tab showing all user, user Mc safesearch is the 8 user from the list

![Mc order](../Pic/2-star/23-mc-order.png)

So try to login using sql injection to get the user token

![sql login](../Pic/2-star/23-sqllogin.png)

Just like the challenge 18 login as admin using credential, find the token 

![MC token](../Pic/2-star/23-mc-token.png)

And decode RS256 

![Decode Rs256](../Pic/2-star/23-mcrs256.png)

Then decode Md5 for the password

![Decode md5](../Pic/2-star/23-mcpass.png)

Login using mc.safesearch@juice-sh.op and Mr. N00dles

![Login](../Pic/2-star/23-mclogin.png)