# Cloud Lab 7 Submission — API Gateway and DynamoDB

- **Student name:** Sreng Sopheakanha
- **Student ID:** e20220477
- **Learner Lab user name:** SRENG_SOPHEAKANHA
- **Date completed:** 22/12/2026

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

The table has a composite primary key: `Name` is the partition key and `Color` is the sort key. Only the combination of the two must be unique. `Apple / Red` and `Apple / Green` share a partition key but have different sort keys, so they are separate items.

2. Your API's `GET` method sends a `POST` request to DynamoDB. Explain why.

The client and DynamoDB use different interfaces. My API offers `GET` to clients because they are only reading data. DynamoDB's HTTP API takes operations such as `GetItem` as `POST` requests, with the operation named in a header and its parameters in a JSON body. API Gateway translates the client's `GET` into that `POST`.

3. What does a mapping template do? Use your GET template as the example: where does each value come from?

A mapping template converts the client's request into the format the backend expects.

| Value sent to DynamoDB | Where it comes from |
|---|---|
| `TableName`: `Fruits` | Fixed text in the template |
| `Key.Name.S` | `$input.params('name')`, the path parameter (`Apple` in `/fruit/Apple`) |
| `Key.Color.S` | `$input.params('color')`, the query string parameter (`Red` in `?color=Red`) |

The `S` tells DynamoDB that the value is a string.

4. What happened when you called `GET /fruit/Apple` **without** the `color` parameter? Why?

The mapping template sends an empty string for `Color` when the parameter is missing. `GetItem` needs the full primary key, and DynamoDB does not allow an empty string as a key value, so no item can be returned.

5. This API has no server and no Lambda function. Name one advantage and one limit of integrating API Gateway directly with DynamoDB.

- **Advantage:** There is no server or function code to maintain, and there is no Lambda cost or cold start.
- **Limit:** Logic is restricted to what mapping templates can do, so complex validation, business rules or multi-step processing are hard to implement.

## Clean up

- [X] `FruitsAPI` deleted.
- [X] `Fruits` table deleted.
