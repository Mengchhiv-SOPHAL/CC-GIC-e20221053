# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** SOPHAL Mengchhiv
- **Student ID:** e20221053
- **Learner Lab user name:** user5763290=SOPHAL_MENGCHHIV
- **Date completed:** 25 December 2026

## 1. DynamoDB table

![Fruits table with partition key Name, sort key Color and status Active](images/01-dynamodb-table.png)

## 2. Table items

![The three items with their Name, Color and Flavor](images/02-dynamodb-items.png)

## 3. REST API resources

![Resources tree with POST under /fruit and GET under /fruit/{name}](images/03-api-resources.png)

## 4. GET mapping template

![GET integration request with the mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request adding Grapes, with the payload and both responses](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request returning the red Apple](images/06-get-request.png)

## 7. Stage and Invoke URL

Invoke URL: `https://2ec5z68jda.execute-api.us-east-1.amazonaws.com/v1`

![Stage v1 and its Invoke URL](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

## Questions

**1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?**

The table has a composite primary key: the partition key `Name` and the sort key `Color`. Only the combination of the two must be unique. `Apple / Red` and `Apple / Green` have the same `Name` but a different `Color`, so they are two different keys. Adding `Apple / Red` again with `put_item` would replace the existing item, not create a second one.

**2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.**

They are two separate requests. The client uses `GET` because it is reading data from my REST API. API Gateway then calls DynamoDB's own API, which only accepts `POST` requests. The action is not chosen by the HTTP method but by its name, here `GetItem`, and the parameters are sent as JSON in the request body.

**3. What does a mapping template do? Use your GET template as the example: where does each value come from?**

A mapping template converts the request that API Gateway receives into the format the backend expects. For `GET /fruit/Apple?color=Red`, my template builds the JSON body for `GetItem`:

| Value in the template | Where it comes from | Result |
|---|---|---|
| `"TableName": "Fruits"` | Written directly in the template | `Fruits` |
| `$input.params('name')` | The `{name}` path parameter in the URL | `Apple` |
| `$input.params('color')` | The `color` query string parameter | `Red` |

The `"S"` tells DynamoDB that the value is a string.

**4. What happened when you called `GET /fruit/Apple` without the `color` parameter? Why?**

The call failed. DynamoDB returned a `ValidationException` instead of an item:

```
{"__type":"com.amazon.coral.validate#ValidationException","message":"One or more parameter values are not valid. The AttributeValue for a key attribute cannot contain an empty string value. Key: Color"}
HTTP status: 200
```

Without `color` in the URL, `$input.params('color')` is empty, so the template sent `"Color": {"S": ""}`. `Color` is the sort key, and `GetItem` needs the full primary key with no empty value, so DynamoDB rejected the request.

Two details are worth noting:

- `color` is marked as required in the method request, but API Gateway only enforces this when a request validator is turned on. Without one, the request still reached DynamoDB.
- The HTTP status is 200 even though the call failed, because the default integration response returns every DynamoDB answer as 200. A client must check the body for an error.

I ran this test after the clean up, on a temporary copy of the API and table with the same GET setup, then deleted the copy.

**5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.**

- **Advantage:** there is less to manage and pay for. There is no server or function code to write, deploy or maintain, and no Lambda cost or cold start.
- **Limit:** there is little room for logic. Mapping templates can reshape data, but complex validation, business rules or combining several services are hard to do and to test. For example, my API returns the raw DynamoDB format, such as `{"S": "Apple"}`, unless I add a response template.

## Problems and how I solved them (optional)

When I tested GET in the console, the response was `{}` with status 200. The value I typed for `name` contained extra text, and then a space before `Apple`, so DynamoDB looked for an item that did not exist. The test log showed the exact key that was sent. After I typed `Apple` alone, the correct item was returned.

## AI note (optional)

I used Claude as a step-by-step guide for this lab and to draft this report. It suggested testing the GET method in the API Gateway console before deploying. I checked this by comparing the response with the item in the DynamoDB table, then by running `get_fruit.py` against the deployed API, which returned the same item. Claude also wrote the script that created the temporary copy for question 4. I ran it, and its first call, with `color=Red`, returned the correct item, which showed that the copy worked.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
