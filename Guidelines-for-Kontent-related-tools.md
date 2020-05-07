Welcome to the Kentico Kontent developers! These guidelines should help you to meet all the requirements needed to create successful tools around Kentico Kontent APIs aligned with Kentico values. It should also give you a solid starting point for development using the framework of your choice.

First of all, you should visit the [Kentico Kontent Docs](https://docs.kontent.ai) which gives you overall knowledge about Kentico Kontent possibilities and existing tools, then check out the values of [Kentico GitHub organization](https://github.com/Kentico/Home#readme).

## Guides

Once you know what you want to achieve and you haven't found an existing tool for that, read through the [naming convetions](https://github.com/Kentico/home/wiki/Naming-conventions) and pick the right name. 

Before you publically offer any tool it is recommended to read through the [Kontent Github checklist for publishing OS project](https://github.com/Kentico/home/wiki/Checklist-for-publishing-a-new-OS-project) to be aware of all enhancements you could include to you project to be viable and serious.

### Analytics

To gauge how much your Project is used, we strongly recommend that the tool sends a `X-KC-SOURCE` header with each request to the API. The value of the header should be formatted like this `<Tool identification>;<Tool version>`, for example, `Acme.KenticoKontent.AwesomeTool;1.0.0`, or some more realistic example would be `@kentico/sourcebit-source-kontent;0.1.42` for [Kontent Sourcebit source plugin](https://www.npmjs.com/package/@kentico/sourcebit-source-kontent/v/0.1.42). The version itself is not required, you could use just `Tool identification` as is using [kentico-kontent-nuxt-module](https://github.com/Domitnator/kentico-kontent-nuxt-module/issues/10), but we strongly recommend to include it in the tracking to distinguish version usage.

This way we can identify the requests coming from your tool and later provide you with information about its usage.

---

If you have any additional questions or comments, you can contact us directly at devrel@kentico.com.

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/wiki/Guidelines-for-Kontent-related-tools?pixel)