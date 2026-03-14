# Challenge 2: DOM XSS

After using the search function, from the url there will be /search?q=
By using this url path replace the part after q= with the xss string:

```
<iframe src="javascript:alert(`xss`)">.
```
Result in triggering a xss attack, seen in a alert that is on the page

![Found solution DOM XSS](../Pic/1-star/2-DOM_XSS_test.png)

Challenge solve 

![Solve challenge DOM XSS](../Pic/1-star/2-DOM_XSS.png)

## Coding challenge

Find the code that cause the problem, the line that have bypasssecuritytrusthtml, cause this render input as html without sanitization

![Found code DOM XSS](../Pic/1-star/2_1-Dxss-code.png)

Fix by removing the bypasssecuritytrusthtml

![Found fix DOM XSS](../Pic/1-star/2_1-Dxss-fix.png)