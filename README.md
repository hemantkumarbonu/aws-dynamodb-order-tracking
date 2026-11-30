# Order Tracking with Amazon DynamoDB

## Problem
An online shop must find all orders of one customer within milliseconds, and update an order's status (for example from Pending to Shipped). The shop has a very large number of orders, so a normal database server would be hard to scale.

## Solution
Use **Amazon DynamoDB**, a serverless NoSQL database. Orders are stored as items in a table with a **partition key** (`customer_id`) and a **sort key** (`order_id`), so one customer's orders can be fetched directly with a **Query** instead of reading the whole table with a **Scan**.

## Architecture

<img width="1657" height="954" alt="dynamodb-architecture" src="https://github.com/user-attachments/assets/c591672c-3608-4860-b2b1-e5c460b64d11" />


| Part | Details |
|---|---|
| Table | `Orders` |
| Partition key | `customer_id` (String) |
| Sort key | `order_id` (String) |
| Capacity mode | Provisioned, 1 read unit and 1 write unit, auto scaling off |
| Tools used | AWS Console, AWS CloudShell, AWS CLI |

## Key concepts
- **NoSQL**: items do not need the same fixed columns
- **Item / attribute**: an item is one record, an attribute is one detail inside it
- **Primary key**: partition key plus sort key. It must be unique for each item
- **Query**: fetch items by key. Fast and cheap
- **Scan**: read the whole table. Slow and costly on large tables
- **RCU / WCU**: read and write capacity units
- **DynamoDB JSON**: each value carries a type letter, for example `S` for string and `N` for number

## Steps
1. Created the table `Orders` with partition key `customer_id` and sort key `order_id`
2. Chose **Provisioned** capacity with 1 RCU and 1 WCU and turned auto scaling off
3. Added four order items (one of them has an extra `gift_message` attribute to show the flexible schema)
4. Ran a **Scan** (all items) and a **Query** for `customer_id = C001` and compared them
5. Updated an order's `order_status` from `Pending` to `Shipped`
6. Deleted one item
7. Repeated the operations from the AWS CLI in CloudShell
8. Deleted the table to avoid charges

## Sample item (DynamoDB JSON)

```json
{
  "customer_id": {"S": "C001"},
  "order_id": {"S": "O1001"},
  "product_name": {"S": "Laptop"},
  "price": {"N": "55000"},
  "order_status": {"S": "Pending"}
}
```

## AWS CLI commands used (CloudShell)

```bash
aws dynamodb list-tables
aws dynamodb put-item --table-name Orders --item '{"customer_id":{"S":"C003"},"order_id":{"S":"O3001"},"product_name":{"S":"Headphones"},"price":{"N":"1999"},"order_status":{"S":"Pending"}}'
aws dynamodb get-item --table-name Orders --key '{"customer_id":{"S":"C003"},"order_id":{"S":"O3001"}}'
aws dynamodb query --table-name Orders --key-condition-expression "customer_id = :c" --expression-attribute-values '{":c":{"S":"C001"}}'
aws dynamodb update-item --table-name Orders --key '{"customer_id":{"S":"C003"},"order_id":{"S":"O3001"}}' --update-expression "SET order_status = :v" --expression-attribute-values '{":v":{"S":"Delivered"}}'
aws dynamodb scan --table-name Orders
```

- `put-item` adds an item, `get-item` fetches one item by its full key
- `query` fetches all items of one partition key, with `:c` as a placeholder for the value
- `update-item` changes an attribute, `scan` reads the whole table

## Screenshots

Table created (Active) with its keys:

![Table]<img width="1365" height="767" alt="1-table-activ" src="https://github.com/user-attachments/assets/872aed10-99ca-4fef-97e6-9c62135cea81" />


Items in the table:

<img width="1365" height="632" alt="Screenshot 2026-11-30 132346" src="https://github.com/user-attachments/assets/669bb3d4-59df-4e59-b693-2394cc4f87c9" />


Query result for `customer_id = C001`:

<img width="1365" height="602" alt="Screenshot 2026-11-30 132929" src="https://github.com/user-attachments/assets/70d2e85b-763f-4e69-b615-b4e17424bfe1" />


Order status updated to Shipped:

<img width="1365" height="678" alt="Screenshot 2026-11-30 133142" src="https://github.com/user-attachments/assets/888cefe2-6a66-4cba-af6b-eb72ce95deba" />


CLI query in CloudShell:

<img width="1363" height="672" alt="Screenshot 2026-11-30 140520" src="https://github.com/user-attachments/assets/e0626ec8-9ab9-4d86-afad-d12256fb6c9c" />


## Problems I faced and how I fixed them

| Problem | Cause | Fix |
|---|---|---|
| Red syntax error when creating an item with normal JSON | The console editor was in DynamoDB JSON mode, which needs a type letter for every value | Used `{"S": "..."}` for text and `{"N": "..."}` for numbers |

## RDS vs DynamoDB

| | RDS (MySQL) | DynamoDB |
|---|---|---|
| Type | Relational (SQL) | NoSQL |
| Structure | Fixed columns | Flexible attributes per item |
| Servers | Database instance to size | Serverless |
| Joins and complex reports | Yes | No |
| Best for | Related tables, reports | Fast key lookups at large scale |

## What I learned
- How partition and sort keys decide how fast data can be found
- Why Query is better than Scan on large tables
- How a flexible schema differs from a relational table
- How to work with DynamoDB from both the console and the AWS CLI
- How provisioned capacity stays within the free allowance

## Clean up
Deleted the `Orders` table. DynamoDB has no servers, so nothing else was left running.

## Tools
AWS (DynamoDB, CloudShell), AWS CLI
