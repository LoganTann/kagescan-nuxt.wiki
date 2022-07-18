If you consider VueJs as intuitive, have a look at Nuxt 3 ! While you can benefit from server side rendering, a lot of features have been added to simplfy your development process.

I once used the 2nd version of Nuxt for my [uni student council's website](https://github.com/LoganTann/bde-faction.fr) and it was great. However, I can confirm that new version of Nuxt is a game changer.

The most amazing feature for me is the **server routes**. It allows creating an API using nuxt's routing features, which allows you to avoid managing a second server for your back-end. Perfect if you have a not-so-big monolithic project. 

## Registering server routes (endpoints)

<img src="https://user-images.githubusercontent.com/28659185/179468902-9795b3be-621f-48eb-9073-b3f8d50ba1f0.png" alt="Directory structure of a server routes" align="right" width="200">

* Nuxt automatically scans files inside the `@/server/api` directory.
* Each files will be registered automatically as routes. Typescript `.ts` is supported out of the box.
* To add a request parameter, surround your `[parameter]` with brackets.
* Suffix your file with `.get`, `.post`...  to match request's HTTP Method. Pretty intuitive.

I cannot explain all the features of automatic routing in this log, so have a look at [Nuxt3's documentation](https://v3.nuxtjs.org/guide/features/server-routes/#usage-examples).

## Basic example


<table><thead><tr><th>Code</th><th>Result</th></tr></thead><tbody><tr><td>

```ts
/**
 * This route just shows hello
 * @file /server/api/articleContent/index.ts
 */
export default defineHandler((event: IncomingMessage) => {
    return "Hello world!";
});
```

</td><td>

**GET /api/articleContent/**

![result : 200 Hello World](https://user-images.githubusercontent.com/28659185/179473584-f43859e6-4c01-401d-8af5-3d458fd30428.png)

</td></tr></tbody></table>

## Concrete example

<table><thead><tr><th>Code</th><th>Result</th></tr></thead><tbody><tr><td>

```ts
import { articleExists, saveArticle } from "@/server/helpers/articles";

/**
 * This route updates an article
 * @file articleContent/[id].put.ts
 */
export default defineHandler(async (event: IncomingMessage) => {
    // get request parameters with event.context.params
    const articleId = event.context.params.id;
    // get request body as JS object with useBody (auto-imported)
    const body = await useBody(event);

    // return HTTP errors by throwing createError(statusCode, statusMessage)
    if (!articleExists(articleId)) {
        throw createError({ statusCode: 404, statusMessage: `Article ${articleId} not found` });
    }
    await saveArticle(body);

    // you can directly a JS object that will be serialized.
    return {
        status: "success",
        message: `Updated article ${articleId}`,
    };
});
```

</td><td>

PUT /api/articleContent/1 (where 1 is an existing article)

![image](https://user-images.githubusercontent.com/28659185/179474264-2d5682ad-30a5-4fa2-8f2c-604a2774bc8a.png)

PUT /api/articleContent/99 (where 99 is an article that does not exists)

![Error](https://user-images.githubusercontent.com/28659185/179474050-6a063f2d-2099-4dcb-98b1-7adad494e1c5.png)

</td></tr></tbody></table>