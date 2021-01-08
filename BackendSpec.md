# DataStructure

`User`

```
{
    email: string(unique),
    password: string(hashed?),
    username: string(unique),
    phoneNumber: string,
    communityName: string,
    admin: boolean,
    registerTime: DateTime,
    firstName: string,
    lastName: string,
    birthday: Date,
    userImage: string(url to s3 storage),
    validateStatus: boolean,
    validateTime: DateTime,
    manager: boolean,
    address: string,
    city: string,
    province: string,
    country: string,
    postcode: string
}
```

`Item`

```
{
    id: string,
    category: string (one of product, service, expertise),
    name: string,
    imageURL: string,
    price: int,
    stock: int,
    description: string,
    discount: float (default to 1),
    subCategoryID: string,
    userID: string (email)
}
```

`SubCategory`

```
{
    id: string,
    name: string,
    userID: string (email)
}
```

`Feedback`

```
{
    id: id,
    itemID: string,
    userID: string (email),
    rating: int (0 to 5),
    createdTime: dateTime,
    description: string
}
```

`Order`

```
{
    id: string,
    buyerID: string (email),
    sellerID: string (email),
    itemID: string,
    quantity: int,
    status: string,
    transactionID: string,
    address: string,
    city: string,
    province: string,
    country: string,
    postcode: string,
    totalItemPrice: int,
    taxPrice: int（0 for now),
    shipingTrackingNumber: string
}
```

`Transaction`

```
{
    id: string,
    senderID: string (email),
    receiverID: string (email),
    time: dateTime,
    creditUnit: int
}
```

# Functions

## Users

| Function Name       | Argument                                                                                                                                                                                       | return value      |
| ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| getAdminUsers       | None                                                                                                                                                                                           | listOf UserObject |
| getUnvalidatedUsers | None                                                                                                                                                                                           | listOf UserObject |
| getUser             | `email`                                                                                                                                                                                        | UserObj           |
| createUser          | `email, username, communityName, password, admin, registerTime, validateStatus, validateTime, manager, phoneNumber, firstName, lastName, birthday, address, city, province, country, postcode` | UserObj           |
| updateUser          | `email`, any of the properties of UserObj that is intended to be updated                                                                                                                       | UserObj           |
| updateUserImage     | `email, userImageBinary`                                                                                                                                                                       | None              |
| deleteUser          | `email`                                                                                                                                                                                        | None              |

## SubCategory

| Function Name     | Argument        | return value          |
| ----------------- | --------------- | --------------------- |
| createSubCategory | `name,userID`   | SubCategoryObj        |
| getSubCategories  | `userID`        | listOf SubCategoryObj |
| deleteSubCategory | `subCategoryID` | None                  |

## Order

| Function Name    | Argument                                         | return value    |
| ---------------- | ------------------------------------------------ | --------------- |
| createOrder      | all Of Properties of OrderObj except `id`        | OrderObj        |
| updateOrder      | `id`, any of the intended properties of OrderObj | OrderObj        |
| getOrder         | `id`                                             | OrderObj        |
| getOrdersOfBuyer | `buyerID, limit(int), startingFrom(int)`         | listOf OrderObj |
| getOrdersOfSeller | `sellerID, limit(int), startingFrom(int)`         | listOf OrderObj |

## Item

| Function Name         | Argument                              | return value   |
| --------------------- | ------------------------------------- | -------------- |
| createItem            | all Of ItemObj except id and imageURL | ItemObj        |
| updateItem            | any of ItemObj except id and imageURL | ItemObj        |
| updateItemImage       | `id, imageBinary`                     | None           |
| getItem               | `id`                                  | ItemObj        |
| deleteItem            | `id`                                  | None           |
| getItemsOfCategory    | `category, limit, startingFrom`       | listOf ItemObj |
| getItemsOfUser        | `userID, limit, startingFrom`         | listOf ItemObj |
| getItemsOfSubCategory | `subCategoryID, limit, startingFrom`  | listOf ItemObj |

## Transaction & Balance

| Function Name         | Argument                                  | return value           |
| --------------------- | ----------------------------------------- | ---------------------- |
| createTransaction     | `senderID, receiverID, creditUnit, time`  | TransactionObj         |
| getTransaction        | `id`                                      | TransactionObj         |
| getTransactionsOfUser | `userID, limit, startingFrom`             | list of TransactionObj |
| getBalance            | `userID`                                  | int                    |
| updateBalance         | `userID, creditUnit (deduct if negative)` | None                   |

## Authentication

| Function Name | Argument          | return value       |
| ------------- | ----------------- | ------------------ |
| signIn        | `email, password` | jwt token, userObj |

## Feedback

| Function Name          | Argument                     | return value        |
| ---------------------- | ---------------------------- | ------------------- |
| createFeedback         | all of FeedbackObj except id | FeedbackObj         |
| getAverageRatingOfItem | `itemID`                     | int                 |
| getAverageRatingOfUser | `userID`                     | int                 |
| getFeedbacksOfItem     | `itemID`                     | list of FeedbackObj |
| getFeedbackOfUser      | `userID`                     | list of FeedbackObj |

## Seach

| Function Name | Argument                                            | return value   |
| ------------- | --------------------------------------------------- | -------------- |
| searchItem    | `searchKeyword, searchOptions, limit, startingFrom` | listOf ItemObj |

### searchOptions

```
{
    category: string,
    subCategory: string,
    priceLow: int,
    priceHigh: int
}
```

    id: string,
    category: string (one of product, service, expertise),
    name: string,
    image: string (url),
    price: int,
    stock: int,
    description: string,
    discount: float (default to 1),
    subCategoryID: string,
    userID: string (email)
