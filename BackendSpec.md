# DataStructure

`User`

```
{
    id: string,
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
    company: string,
    userImage: string(url to s3 storage),
    validateStatus: boolean,
    validateTime: DateTime,
    banned: boolean,
    manager: boolean,
    address: string,
    city: string,
    province: string,
    country: string,
    postcode: string，
    shoppingCart: [itemId],
    items: [itemId],
    walletAddress:string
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
    userEmail: string (email),
    averageRating: int (0 to 5),
    numberOfFeedbacks: int,
    communityName: string,
    createdTime: dateTime,
    city: string,
    province: string
}
```

`Feedback`

```
{
    id: id,
    itemID: string,
    userEmail: string (email),
    raterEmail: string,
    rating: int (0 to 5),
    createdTime: dateTime,
    description: string
}
```

`Order`

```
{
    id: string,
    buyerEmail: string,
    sellerEmail: string,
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
    shipingTrackingNumber: string,
    createdTime: dateTime

}
```

`Transaction`

```
{
    id: string,
    senderEmail: string (email),
    receiverEmail: string (email),
    adminEmail: string,
    createdTime: dateTime,
    creditUnit: int,
    transactionToken: string
}
```

# Functions

## Users

| Function Name                            | Argument                                  | return value      |
| ---------------------------------------- | ----------------------------------------- | ----------------- |
| getAdminUsers                            | communityName (optional)                  | listOf UserObject |
| getUnvalidatedUsers (except admins)                       | communityName (optional                   | listOf UserObject |
| getNumOfValidatedUsers (except admins)   | communityName (optional)                  | int               |
| getNumOfUnvalidatedUsers (except admins) | communityName (optional)                  | int               |
| getUser                                  | `email`                                   | UserObj           |
| createUser                               | all of UserObj's properties               | UserObj           |
| updateUser                               | `email`, any of the properties of UserObj | UserObj           |
| updateUserImage                          | `email, userImageBinary`                  | None              |
| deleteUser                               | `email`                                   | None              |

## Order

| Function Name     | Argument                                                     | return value    |
| ----------------- | ------------------------------------------------------------ | --------------- |
| createOrder       | all Of Properties of OrderObj except `id`                    | OrderObj        |
| updateOrder       | `id`, any of the intended properties of OrderObj             | OrderObj        |
| getOrder          | `id`                                                         | OrderObj        |
| getOrdersOfBuyer  | `buyerEmail, limit(int), page(int), reversed(boolean)`  | listOf OrderObj |
| getOrdersOfSeller | `sellerEmail, limit(int), page(int), reversed(boolean)` | listOf OrderObj |

## Item

| Function Name         | Argument                                                             | return value   |
| --------------------- | -------------------------------------------------------------------- | -------------- |
| createItem            | all Of ItemObj except id and imageURL                                | ItemObj        |
| updateItem            | any of ItemObj except id and imageURL                                | ItemObj        |
| updateItemImage       | `id, imageBinary`                                                    | None           |
| getItem               | `id`                                                                 | ItemObj        |
| deleteItem            | `id`                                                                 | None           |
| getItemsOfCategory    | `category, limit,  page, reversed(boolean), communityName`        | listOf ItemObj |
| getItemsOfSubCategory | `subCategoryName, limit, page, reversed(boolean), communityName` | listOf ItemObj |
| getNewestItems        | `limit, communityName, category (optional)`                   | listOf ItemObj |
| itemsOfUser        | `limit, page, userEmail, reversed(boolean)`                           | listOf ItemObj |
| searchItem         | `searchKeyword, category,subCategoryName, limit, page, communityName` | listOf ItemObj |

## Transaction & Balance

| Function Name         | Argument                                                  | return value           |
| --------------------- | --------------------------------------------------------- | ---------------------- |
| createTransaction     | allOfTransaction Object's Attr except ID | TransactionObj         |
| getTransaction        | `id`                                                      | TransactionObj         |
| getTransactionsOfUser | `userID, limit, page,reversed(boolean)`                             | list of TransactionObj |


## Feedback

| Function Name          | Argument                     | return value        |
| ---------------------- | ---------------------------- | ------------------- |
| createFeedback         | all of FeedbackObj except id | FeedbackObj         |
| getAverageRatingOfUser | `userEmail`                  | int                 |
| getFeedback            | `feedbackID`                 | FeedbackObj         |
| getFeedbacksOfUser     | `userEmail`                  | list of FeedbackObj |
| getFeedbacksOfRater    | `raterEmail`                 | list of FeedbackObj |
