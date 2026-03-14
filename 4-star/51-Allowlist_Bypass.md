# Challenge 51 Allowlist Bypass

In the main.js will be able to see the the redirect url looks like, by adding /redirect?to=(url) to the juice shop url

![Redirect](../Pic/4-star/51-redirect.png)

But when use to redirect, because the url is not in the allow redirect url list

![Not allow](../Pic/4-star/51-Notallow.png)

So for it to works, need to add another redirect to a allow one of which is https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm

![Allow](../Pic/4-star/51-Valid.png)

After adding another, it work because it only check the valid part is in the url or not "/redirect?to=https://en.wikipedia.org/wiki/Database_schema/redirect?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm"

![Right](../Pic/4-star/51-Right.png)

Result

![Result](../Pic/4-star/51-Result.png)

## Coding challenge

The problem is it only check if the url include the allow url when redirect

![Found code](../Pic/4-star/51_1-Foundcode.png)

Fix it by only allow redirect for url in the list

![Fix](../Pic/4-star/51_1-Fix.png)