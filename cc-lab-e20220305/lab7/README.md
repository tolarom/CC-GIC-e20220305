# Cloud Lab 7 Submission — API Gateway and DynamoDB

Copy this template to `cc-lab-YOUR_ID/lab7/README.md` in your own repository. Follow [the instructions](lab7-instruction.md). Put your screenshots in `lab7/images/` and your three scripts in `lab7/`.

- **Student name:**
- **Student ID:**
- **Learner Lab user name:**
- **Date completed:**

---

## 1. DynamoDB table

![Fruits table](images/01-dynamodb-table.png)

## 2. Table items

![Items in the Fruits table](images/02-dynamodb-items.png)

## 3. REST API resources

![API resources and methods](images/03-api-resources.png)

## 4. GET mapping template

![GET mapping template](images/04-get-mapping-template.png)

## 5. POST /fruit

![POST request](images/05-post-request.png)

## 6. GET /fruit/{name}

![GET request](images/06-get-request.png)

## 7. Stage and Invoke URL

![Stage v1](images/07-stage.png)

## Scripts

- [populate_table.py](populate_table.py)
- [get_fruit.py](get_fruit.py)
- [add_fruit.py](add_fruit.py)

---

## Questions

1. `Apple / Red` and `Apple / Green` are two separate items. Why does DynamoDB accept two items with the same `Name`?
2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.
3. What does a mapping template do? Use your GET template as the example: where does each value come from?
4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why?
5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

## Answers

1. DynamoDB uses `Name` and `Color` together as the primary key. `Apple / Red` and `Apple / Green` have different colors, so DynamoDB stores them as separate items.

2. The client uses `GET` to read a fruit. API Gateway sends a `POST` to DynamoDB because the `GetItem` action takes the item's key in a JSON request body. `GetItem` reads the item.

3. The mapping template converts the incoming request into the JSON format DynamoDB expects. For `GET /fruit/Apple?color=Red`, the table name `Fruits` is fixed in the template. `Apple` comes from the `{name}` path parameter, and `Red` comes from the `color` query parameter. The template places them in `Key.Name` and `Key.Color`. The `S` tag marks each value as a string.

4. Calling `GET /fruit/Apple` without `color` should return an error. DynamoDB needs both `Name` and `Color` to look up one item. Without `Color`, the primary key is incomplete.

5. **Advantage:** API Gateway can read and write fruit records directly, so there is less code to maintain. **Limit:** Custom logic, such as checking another service before saving a record, is harder to implement with direct integration.

## Problems and how I solved them

GET returned a `ValidationException`. After redeploying to `v1`, I retried and got the red apple.

## AI note

AI suggested testing GET directly. The test returned `Apple`, `Red`, and `Sweet`.

## Clean up

- [x] `FruitsAPI` deleted.
- [x] `Fruits` table deleted.
