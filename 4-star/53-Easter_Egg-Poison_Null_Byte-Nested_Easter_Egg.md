# Challenge 53 Easter Egg & Poison Null Byte & Nested Easter Egg

On past challenge that involved ftp already seen the esater egg

![ftp](../Pic/4-star/53-Ftp.png)

But access denied becase only .md and .pdf file are allow download and read 

![Failed](../Pic/4-star/53-Fail.png)

The way to download is by adding the allow extension and using url encoded null byte %00, so the payload like this "eastere.gg%2500.pdf". The null byte is double eurl encoded when the url get decode, null byte make the server ignor everthing behind it so eastere.gg is download in a file name "eastere.gg%00.pdf"

![Download](../Pic/4-star/53-Download.png)

By now this should solve 2 challenge

![Result](../Pic/4-star/53-Result.png)

But the download file have easter string "L2d1ci9xcmlmL25lci9mYi9zaGFhbC9ndXJsL3V2cS9uYS9ybmZncmUvcnR0L2p2Z3V2YS9ndXIvcm5mZ3JlL3J0dA=="

![File](../Pic/4-star/53-File.png)

By using Base64 decode and ROT13 show a new path

![Hidden](../Pic/4-star/53-Hidden.png)

The path lead to a weird plannet

![Plannet](../Pic/4-star/53-Plannet.png)

And this complete the challenge Nested Easter Egg

![Result2](../Pic/4-star/53-Result2.png)