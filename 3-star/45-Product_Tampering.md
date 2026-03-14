# Challenge 45 Product Tampering

When search for the product OWASP SSL Advanced Forensic Tool (O-Saft), the response contain the url as the value of a key description

![Request](../Pic/3-star/45-Request.png)

But to make a PUT request, need to find a request that query the product directly, one of them is to add product to basket.
In the main.js found that the /api/products

![API](../Pic/3-star/45-Anotherapi.png)

To solve this, i use the admin account and click on the product to get a request for review

![Review](../Pic/3-star/45-Review.png)

By changing the path of the request packet to /api/products/9

![Changing](../Pic/3-star/45-Chance.png)

Change the packet to a PUT request, add content-type and content-length by copy the response, add the new description.

![Right](../Pic/3-star/45-Right_request.png)

Result:

![Result](../Pic/3-star/45-Result.png)

## Coding challenge

The problem is everyone including non-login users can use PUT request seen in the comment out PUT request only for logined users

![Found code](../Pic/3-star/45_1-Foundcode.png)

Fix it by removing both the post and put request for getting product

![Fix](../Pic/3-star/45_1-Fix.png)