# Challenge 47 Security Advisory

The hint given for this is to look at the security.txt, go to /.well-known/security.txt

![secure](../Pic/3-star/47-security_txt.png)

In the file there is the url http://localhost:3000/.well-known/csaf/provider-metadata.json, in which contain metadata most important the word "csaf_trusted_provider"

![Meta](../Pic/3-star/47-meta.png)

And going to the url http://localhost:3000/.well-known/csaf/, show some file and 3 folder label 2017, 2021, 2024

![Folder](../Pic/3-star/47-Folder.png)

In each folder contain a .json that detail on the vulnerability, .asc contain the PGP key, .sha512 contain the sha512 checksum

![each](../Pic/3-star/47-eachfolder.png)

By checking each .json file, the juice-shop-sa-20200513-express-jwt.json in folder 2017 mark as "known_affected", fix pending seen in "We will soon release a patch"

![2017](../Pic/3-star/47-2017-Found.png)

So just download the .sha512 of this folder and post it the contact form

![Post it](../Pic/3-star/47-Sendhash.png)

Result after sending

![Result](../Pic/3-star/47-Result.png)