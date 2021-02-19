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
    postcode: string，
    shoppingCart: [itemId],
    items: [itemId]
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
    subCategoryName: string,
    userID: string (email),
    averageRating: int (0 to 5),
    feedbacks: [feedbackId]
}
```

`Feedback`

```
{
    id: id,
    itemID: string,
    userID: string (email),
    raterID,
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
    creditUnit: int,
    transactionToken: string
}
```

# Functions

## Users

| Function Name                            | Argument                                                                 | return value      |
| ---------------------------------------- | ------------------------------------------------------------------------ | ----------------- |
| getAdminUsers                            | community (optional)                                                     | listOf UserObject |
| getUnvalidatedUsers                      | community (optional                                                      | listOf UserObject |
| getNumOfValidatedUsers (except admins)   | community (optional)                                                     | int               |
| getNumOfUnvalidatedUsers (except admins) | community (optional)                                                     | int               |
| getUser                                  | `email`                                                                  | UserObj           |
| createUser                               | all of UserObj's properties                                              | UserObj           |
| updateUser                               | `email`, any of the properties of UserObj that is intended to be updated | UserObj           |
| updateUserImage                          | `email, userImageBinary`                                                 | None              |
| deleteUser                               | `email`                                                                  | None              |

## Order

| Function Name     | Argument                                                     | return value    |
| ----------------- | ------------------------------------------------------------ | --------------- |
| createOrder       | all Of Properties of OrderObj except `id`                    | OrderObj        |
| updateOrder       | `id`, any of the intended properties of OrderObj             | OrderObj        |
| getOrder          | `id`                                                         | OrderObj        |
| getOrdersOfBuyer  | `buyerID, limit(int), startingFrom(int), reversed(boolean)`  | listOf OrderObj |
| getOrdersOfSeller | `sellerID, limit(int), startingFrom(int), reversed(boolean)` | listOf OrderObj |

## Item

| Function Name         | Argument                                                             | return value   |
| --------------------- | -------------------------------------------------------------------- | -------------- |
| createItem            | all Of ItemObj except id and imageURL                                | ItemObj        |
| updateItem            | any of ItemObj except id and imageURL                                | ItemObj        |
| updateItemImage       | `id, imageBinary`                                                    | None           |
| getItem               | `id`                                                                 | ItemObj        |
| deleteItem            | `id`                                                                 | None           |
| getItemsOfCategory    | `category, limit, startingFrom, reversed(boolean), Community`        | listOf ItemObj |
| getItemsOfSubCategory | `subCategoryName, limit, startingFrom, reversed(boolean), Community` | listOf ItemObj |
| getNewestItems        | `limit, community (optional), category (optional)`                   | listOf ItemObj |

## Transaction & Balance

| Function Name         | Argument                                                  | return value           |
| --------------------- | --------------------------------------------------------- | ---------------------- |
| createTransaction     | `senderID, receiverID, creditUnit, time,transactionToken` | TransactionObj         |
| getTransaction        | `id`                                                      | TransactionObj         |
| getTransactionsOfUser | `userID, limit, startingFrom`                             | list of TransactionObj |
| addCreditToUser       | `userId, creditUnit`                                      |                        |

## Authentication

| Function Name | Argument          | return value                         |
| ------------- | ----------------- | ------------------------------------ |
| signIn        | `email, password` | jwt token, userObj (except password) |

## Feedback

| Function Name          | Argument                     | return value        |
| ---------------------- | ---------------------------- | ------------------- |
| createFeedback         | all of FeedbackObj except id | FeedbackObj         |
| getAverageRatingOfUser | `userID`                     | int                 |
| getFeedback            | `feedbackID`                 | FeedbackObj         |
| getFeedbacksOfUser     | `userID`                     | list of FeedbackObj |
| getFeedbacksOfRater    | `raterID`                    | list of FeedbackObj |

## Seach

| Function Name | Argument                                                                  | return value   |
| ------------- | ------------------------------------------------------------------------- | -------------- |
| searchItem    | `searchKeyword, category,subCategoryName, limit, startingFrom, community` | listOf ItemObj |
