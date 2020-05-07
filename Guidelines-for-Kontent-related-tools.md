Welcome to the Kentico Kontent developers! These guidelines should help you meet all the requirements needed to create successful tools around Kentico Kontent APIs aligned with Kentico's values. It should also give you a solid starting point for development using the framework of your choice.

First of all, you should visit the [Kentico Kontent Docs](https://docs.kontent.ai) which gives you overall knowledge about Kentico Kontent possibilities and existing tools, then check out the values of [Kentico GitHub organization](https://github.com/Kentico/Home#readme).

## Guides

Once you know what you want to achieve and you haven't found an existing tool for that, read through the [naming convetions](https://github.com/Kentico/home/wiki/Naming-conventions) and pick the right name. 

Before you publically offer any tool, it is recommended to read through the [Kontent Github checklist for publishing OS project](https://github.com/Kentico/home/wiki/Checklist-for-publishing-a-new-OS-project) to be aware of all enhancements you could implement to make the project more credible and well-perceived by the community.

### Analytics

To be able to better measure the adoption of your project, the tool should include the `X-KC-SOURCE` header with each request sent to the Kentico API ([Delivery](https://docs.kontent.ai/reference/delivery-api), [Management](https://docs.kontent.ai/reference/management-api-v2), and [Assets](https://docs.kontent.ai/reference/image-transformation)). The value of the header should be formatted as follows: `<Tool identification>;<Tool version>`, for example, `Acme.KenticoKontent.AwesomeTool;1.0.0`, or some more realistic example would be `@kentico/sourcebit-source-kontent;0.1.42` for [Kontent Sourcebit source plugin](https://www.npmjs.com/package/@kentico/sourcebit-source-kontent/v/0.1.42). The version itself is not required, you could use just `Tool identification` as is using [kentico-kontent-nuxt-module](https://github.com/Domitnator/kentico-kontent-nuxt-module/issues/10), but we strongly recommend to include it to be able to track adoption among multiple versions.

If you follow this recommendation, we can provide you with aggregated analytic data about your tool's usage later on.

---

If you have any additional questions or comments, you can contact us directly at devrel@kentico.com.

![Analytics](https://kentico-ga-beacon.azurewebsites.net/api/UA-69014260-4/Kentico/wiki/Guidelines-for-Kontent-related-tools?pixel)