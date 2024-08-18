Some sites set bad and ugly fonts, or fonts that look bad on winxp only. This is the tour how to fix

## Inspect element of the page

Right click on the bad font and choose Inspect element
![](https://user-images.githubusercontent.com/19492771/97759693-99e1b780-1b12-11eb-8e5e-7f5b992c6181.png)

## Look above for class word.
![](https://user-images.githubusercontent.com/19492771/97759950-25f3df00-1b13-11eb-8526-310bb844377f.png)

## Copy the value by right click
![](https://user-images.githubusercontent.com/19492771/97760092-6f442e80-1b13-11eb-9db0-b4c95355c4fe.png)

## UserContent.css

Close the browser, open the profile folder and look for the chrome folder inside, if it is no such folder then create it, There is a file UserContent.css, create it if not exists. Add to the file this below, set font-family and size values you want and save the file. Then launch the browser and see changes.

`@-moz-document domain("spacesimcentral.com") {`\
`.entry-content {font-family: Verdana !important;`\
`  font-size: 150% !important;`\
` }`\
`}`

## Second site
![](https://user-images.githubusercontent.com/19492771/97760743-eded9b80-1b14-11eb-971b-45161a764f1b.png)

`@-moz-document domain("www.eso.org") {`\
`.news-teaser {font-family: Arial !important;`\
`  font-size: 120% !important;`\
` }`\
`}`