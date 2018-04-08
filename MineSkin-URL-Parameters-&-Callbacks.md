# URL Parameters & Callbacks

MineSkin allows you to use your own website as a base for skin generation.  
You can redirect users to the MineSkin website with URL parameters for the skin image etc., and your users will be redirected back to your website with the ID of the newly generated skin.  

## Parameters

| Name              | Description   |
| ----------------- | --------------------------- |
| generateUrl       | The URL of the skin image |
| generateName      | (optional) Specify a name for the generated skin |
| generatePrivate   | (optional) If present, the skin won't be visible in the gallery |
| generateCallback  | If present, redirect the user to the specified URL after the skin is generated (see below for details) |  


### Callback

If the `generateCallback` parameter is set, the user will be redirected to that URL and if it contains the `:id` placeholder, it will be replaced with the newly generated skin ID.
 
 
 
 
## Example

The link below redirects to MineSkin with the skin image from `https://crafatar.com/skins/bcd2033c63ec4bf88aca680b22461340` and then redirects to `https://inventivetalent.org/skinTest/<ID here>`

https://mineskin.org/?generateUrl=https:%2F%2Fcrafatar.com%2Fskins%2Fbcd2033c63ec4bf88aca680b22461340&generateCallback=https:%2F%2Finventivetalent.org%2FskinTest%2F:id

**Note:** The page you end up on doesn't actually have any content, it's just a proof-of-concept for the ID in the url