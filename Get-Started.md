For all requests, you will need to instantiate the LuisProgClient class. If you will create a new Knowledge Base you need pass only your SubscriptionKey, for the others requests you need pass KnowledgeId too.

Use the namespace: QnAMaker.Helpers

Ex:

`var qnaClient = new QnAMakerClient("knowledgeId", "subscriptionKey");`

You can change endpoint, by default is _https://westus.api.cognitive.microsoft.com/qnamaker/v2.0/knowledgebases/_

Ex:

`var qnaClient = new QnAMakerClient("knowledgeId", "subsctionKey", "newEndPoint");`

## **Knowlegde Base**

### **Create**

You need pass the name of new knowledgde base. The result is a class with status of sucess, error code and error message, if call completed with successfully, set attribute KnowledgeId in the qnaClient.

Ex:

`var newKnowledgeBase = new KnowledgeBase { Name = "New Name" };`

`var result = await qnaClient.CreateKnowledgeBase(newKnowledgeBase);`

### **Delete**

The result is a class with status of sucess, error code and error message.

Ex:

`var result = await qnaClient.DeleteKnowledgeBase();`

### **Update**

The result is a class with status of sucess, error code and error message.

Ex:

`var updateKnowledgeBase = new UpdateKnowledgeBase`
            `{`
                `Add = new UpdatePairs`
                `{`
                    `Pairs = newPairs, Urls = newUrls`
                `},`
                `Delete = new UpdatePairs`
                `{`
                    `Pairs = deletePairs, Urls = deleteUrls`
                `}`
            `};`

`var result = await qnaClient.UpdateKnowledgeBase(updateKnowledgeBase);`

### **Download**

If call completed with successfully return string with Kno

Ex:

`var result = await qnaClient.DownloadKnowlegdeBase();`
