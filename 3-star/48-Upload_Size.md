# Challenge 48 Upload Size

First upload a file that meets the requirement to get the request body, seen the request contain the whole pdf content

![File-upload](../Pic/3-star/48-Fileupload.png)

So the way to do this is to copy all content of a pdf that is larger than 100kb and replace the PDF in the current request and send it
### Note sometime return a 500 file too large, i just resend the valid request again then send the modified one

![Change](../Pic/3-star/48-Send.png)

Result

![Result](../Pic/3-star/48-Result.png)