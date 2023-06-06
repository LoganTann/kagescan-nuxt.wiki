* ContentDoc uses ContentRenderer and ContentQuery under the hood
  * 👉 we can render our article using `<ContentRenderer :value="toRender" />`
* The value attributes expects an *abstract* syntax tree that you can fetch using `QueryContent.findOne` 
  * 👉 Which means we can provide our own tree instead of relying on the QueryBuilder nuxt content offers to us. 
* As the abstract syntax tree is a javascript object, we can store the stringified ast in a database
  * 👉  no need to rely on files in the `/content` folder and the content query api.
