# Challenge 18 Password Strength

After login to admin, token for it can be found using inspect tool in application tab

![Found admin token](../Pic/2-star/18-admin_token.png)

Decode in CyberChef using Base64 decode

![Decode base64](../Pic/2-star/18-Base64decode_admintoken.png)

Base on the result show RS256 algorithm for encoding the token, found admin user email "admin@juiceshop-sh.op"and encoded password

![Decode RS256](../Pic/2-star/18-RS256_decode.png)

After decode with RS256, using crark station to decode the encoded password, found the password is admin123 encoded using md5 

![Decode pass](../Pic/2-star/18-password_decode_md5.png)

Try to login using those credential 

![Login without sqlinject](../Pic/2-star/18-Tryadmin_pass.png)

After logining in

![Login result](../Pic/2-star/18-Login-admin-pass-result.png)

## Coding challenge

Found the problem is just takes the password and encode them

![Found code](../Pic/2-star/18_1-Foundcode.png)

Fix by no following the common rule for password safety, like 10 character and not in common password

![Fix](../Pic/2-star/18_1-fix.png)