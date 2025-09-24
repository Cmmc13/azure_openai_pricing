# azure_openai_pricing

 This script retrieves the capabilities and usage cost of every OpenAI model deployed under the specified resource group. 
 > Note: Sometimes local DataZone SKU's prices are not returned. In these cases, it is considered 110% of the prices listed under the `GlobalStandard` SKU for that model. This is just an estimate based on a brief analysis, but if someone finds a better estimate, feel free to share!

`getPrices` does not require Azure authentication. Thus, as long as you save the cost meters of each model, you can easily update the prices at runtime.

```python
import requests
AZURE_SUBSCRIPTION_ID="<azure_subscription_id>"
AZURE_RESOURCE_GROUP="<resource_group>"

from azure.identity import DefaultAzureCredential
token=DefaultAzureCredential().get_token("https://management.azure.com/.default").token

account_location={(account["name"],account["location"]) for account in requests.get(f"https://management.azure.com/subscriptions/{AZURE_SUBSCRIPTION_ID}/resourceGroups/{AZURE_RESOURCE_GROUP}/providers/Microsoft.CognitiveServices/accounts?api-version=2025-06-01", headers={"Authorization":"Bearer "+token}).json().get("value",[])}

def getModelDetails(location, model, version):
    url = f"https://oai.azure.com/api/{location}/modelregistry/v1.0/registry/models?assetIdOrReference=azureml://registries/azure-openai/models/{model}/versions/{version}"
    response = requests.get(url).json()

    return {
        "inputModalities": [x.strip() for x in response.get("kvTags", {}).get("inputModalities", 'text').split(',')],
        "outputModalities": [x.strip() for x in response.get("kvTags", {}).get("outputModalities", 'text').split(',')],
        "description": "\n\n".join([x for x in [response.get("description", ""), response.get("kvTags",{}).get("notes",""), response.get("kvTags",{}).get("evaluation","")] if x!=""]),
        "maxInputTokens": response.get("kvTags", {}).get("textContextWindow", None),
        "maxOutputTokens": response.get("kvTags", {}).get("maxOutputTokens", None),
        "releaseDate":response.get("createdTime", None),
    }


def getModelCostAndDeprecation(prices, models, deployment):
    deploymentSKU= deployment.get("sku", {}).get("name", None)
    deploymentModel=deployment.get("properties", {}).get("model", {})
    def getCachedTokens(sku):
        for cost in sku.get("costs", []):
            if cost.get("name") in ["CachedContextToken"]:
                meter=cost.get("meterId", None)
                if not meter:
                    meter=cost.get("meterId", None)
                return cost.get("meterId", None)
        return None

    def getInputTokens(sku):
        for cost in sku.get("costs", []):
            if cost.get("name") in ["TotalToken","ContextToken","NoCachedContextToken"]:
                return cost.get("meterId", None)
        return None

    def getOutputTokens(sku):
        for cost in sku.get("costs", []):
            if cost.get("name") in ["TotalToken","GeneratedToken"]:
                return cost.get("meterId", None)
        return None

    for m in models:
        model2=m["model"]
        if model2["name"] == deploymentModel.get("name") and model2["version"]==deploymentModel.get("version"):
            skus= model2.get("skus", [])
            correctSKU=[sku for sku in skus if sku.get("name") == deploymentSKU][0]
            globalSKU=[sku for sku in skus if sku.get("name") == "GlobalStandard"]
            globalSKU=globalSKU[0] if globalSKU else None
            hasMeter=getOutputTokens(correctSKU)
            useSKU=correctSKU if hasMeter or globalSKU is None else globalSKU
            return {
                "deprecation": model2.get("deprecation", {}).get("inference", None),
                "costPer1M": {
                    #if local meter is not found, it is considered 110% of the global standard meter, it's not perfect, but clos enough
                    "cachedInput": prices.get(getCachedTokens(useSKU),0)*(1 if hasMeter else 1.1),
                    "input": prices.get(getInputTokens(useSKU),0)*(1 if hasMeter else 1.1),
                    "output": prices.get(getOutputTokens(useSKU),0)*(1 if hasMeter else 1.1),
                    "isEstimate": not hasMeter
                },
                "costMeter":{
                    "cachedInput": getCachedTokens(useSKU),
                    "input": getInputTokens(useSKU),
                    "output": getOutputTokens(useSKU),
                    "isEstimate": not hasMeter
                }
            }

    return {
        "deprecation": None,
        "costPer1M": {
            "cachedInput": None,
            "input": None,
            "output": None
        },
        "costMeter":{
            "cachedInput": None,
            "input": None,
            "output": None
        }
    }

def getPrices(location):
    prices = {}
    api_url = "https://prices.azure.com/api/retail/prices"
    query = f"productName eq 'Azure OpenAI' and armRegionName eq '{location}'"
    response = requests.get(
        api_url, params={'currencyCode': 'EUR', '$filter': query})
    response.raise_for_status()
    response = response.json()

    def parse_price_data(prices, json_data):
        for item in json_data['Items']:
            if item['unitOfMeasure'] == "1K":
                prices[item["meterId"]] = item['unitPrice']*1000
            else:
                prices[item["meterId"]] = item['unitPrice']
        return prices

    nextPage = response['NextPageLink']
    parse_price_data(prices, response)
    while (nextPage):
        response = requests.get(nextPage).json()
        nextPage = response['NextPageLink']
        parse_price_data(prices, response)
    return prices

allModels = []
for account,location in account_location:
    prices=getPrices(location)
    deployments = requests.get(f"https://management.azure.com/subscriptions/{AZURE_SUBSCRIPTION_ID}/resourceGroups/{AZURE_RESOURCE_GROUP}/providers/Microsoft.CognitiveServices/accounts/{account}/deployments?api-version=2025-06-01", headers={"Authorization":"Bearer "+token}).json().get("value",[])
    azureOpenAIModels=requests.get(f"https://management.azure.com/subscriptions/{AZURE_SUBSCRIPTION_ID}/providers/Microsoft.CognitiveServices/locations/{location}/models?api-version=2025-06-01", headers={"Authorization":"Bearer "+token}).json().get("value")
   
    for deployment in deployments:
        parsed=deployment["properties"]
        apis= [api for api in parsed.get("capabilities").keys() if api in ["chatCompletion","responses"]]
        apis.sort(reverse=True)
        if not apis:
            print(f"Skipping deployment {deployment['name']} with unsupported capabilities.")
            continue
        model=parsed.get("model").get("name")
        version=parsed.get("model").get("version")
        details= getModelDetails(location,model, version)
        if parsed.get("capabilities").get("responses"):
            details["outputModalities"].append("json-schema")
        else:
            details["outputModalities"].append("json-object")

        allModels.append({**{
            "deploymentName": deployment["name"],
            "location": location,
            "account": account,
            "provider": parsed.get("model").get("format"),
            "id": deployment["id"]},
            **getModelCostAndDeprecation(prices,azureOpenAIModels, deployment),
            **details,
            "apis":apis,
            "reasoning": parsed.get("capabilities").get("reasoningSummary", False),
            "model":model,
            "version":version,
            "maxInputTokens":int(details.get("maxInputTokens") if details.get("maxInputTokens") else parsed.get("capabilities").get("maxContextToken", "0")),
            "maxOutputTokens":int(details.get("maxOutputTokens") if details.get("maxOutputTokens") else parsed.get("capabilities").get("maxOutputToken", "0")),
            })
print(allModels)
```
