# Challenge 52 Christmas Special

Using the tactic of a previous challenge Database Schema getting all table info, one of which is the Products

![Product](../Pic/4-star/52-Db.png)

So using "')) UNION SELECT * FROM Products WHERE deletedAt IS NOT NULL--" to list all product that got deleted, found "Christmas Super-Surprise-Box (2014 Edition)"

![Delete](../Pic/4-star/52-Delete.png)

Next to add to basket, need the add to basket request then replace the product id with 10 (seen in the picture above the id of the deleted product)

![Modified](../Pic/4-star/52-Mod.png)

If success, the product should appear in the basket 

![Success](../Pic/4-star/52-Success.png)

Complete the payment process and solve the challenge

![Result](../Pic/4-star/52-Result.png)