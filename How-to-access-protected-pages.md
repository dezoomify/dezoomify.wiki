Zoomable image viewing pages can be *restricted* in different ways.

 1. Sometimes, they are on a site where you have to be logged in to view the images.
 1. Sometimes, the site tries to detect where you are requesting the image from. If you are requesting it from a foreign site, it may return a *403 Forbidden* response.

In both cases, the restriction can be lifted by sending the right [HTTP headers](https://en.wikipedia.org/wiki/List_of_HTTP_header_fields) to the site. dezoomify has some support for that.

## When you have to be logged in to access the image viewer

In the first case, when the page is protected by login, the site usually learns about the connected users via *cookies*. You can have dezoomify send the necessary cookies to the site by following this procedure:

 * Find the cookie that authenticates you on the site.
    * (in firefox, from the site's page, you can do "Ctrl-I" > "Security" > "View Cookies"
 * Open dezoomify.
 * Open the web console inside dezoomify. (In firefox: Ctrl-Maj-K)
 * Type: `ZoomManager.cookies = "Cookie1=Value1; Cookie2=Value2"`(replace *Cookie1*, *Value1*, etc., by the actual name of your cookies, that you found at step 1).
 * Paste the Url of your session-protected page in dezoomify, as you would do normally.
 * Press *Submit*
 * Enjoy