# Challenge 31 Login Bender

Using sql injection with id=3 to login as Jim

![Bender sql](../Pic/3-star/31-id=3.png)

Result

![Result](../Pic/3-star/31-Blender.png)

## Coding challenge

The vulnerbility is the sql query use user input as the direct values for the query

![sql query](../Pic/3-star/31_1-Foundcode.png)

Fix it by using prepare Statement

![Fix](../Pic/3-star/31_1-Fix.png)