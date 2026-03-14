# Challenge 55 Expired Coupon

First goes to the main.js and find the past campaigns 

![Past campaigns](../Pic/4-star/55-Pastcamp.png)

One of which is WMNSDY2019 but when enter the code will be invalid

![Invalid](../Pic/4-star/55-Invalid.png)

Checking the data of the coupon show Thu, 07 Mar 2019 23:00:00 GMT (3/7/2019, 11:00:00 PM GMT+7)

![Check date](../Pic/4-star/55-Date.png)

So in ubuntu use to set data to march 8th after the the coupon just active

``` bash
sudo timedatectl set-ntp off
sudo date --set="2019-03-08 11:00:00"
timedatectl
sudo timedatectl set-ntp on # Reset when complete the challenge
```

![Date change](../Pic/4-star/55-Setdate.png)

Tried the coupon again 

![Coupon](../Pic/4-star/55-Valid.png)

Complete the payment and solve the challenge

![Result](../Pic/4-star/55-Result.png)