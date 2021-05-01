Find the repo [here](https://github.com/MacAquafina/reframery-api)

# DataStructure

## `User`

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
    items: [itemId],
    currentCredit: int,
    walletAddress: string
}
```
## `Cart`
```
{
    id: string,
    userEmail: string,
    cartName: string,
    items: [{itemId: string, count: int}],
    createTime: DateTime
}
```

## `Item`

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

## `Feedback`

```
{
    id: id,
    itemId: string,
    userEmail: string (email),
    raterEmail: string,
    rating: int (0 to 5),
    createdTime: dateTime,
    description: string
}
```

## `Order`

```
{
    id: string,
    buyerEmail: string,
    sellerEmail: string,
    itemId: string,
    quantity: int,
    status: string,
    transactionId: string,
    address: string,
    city: string,
    province: string,
    country: string,
    postcode: string,
    totalItemPrice: int,
    taxPrice: int（0 for now),
    shippingTrackingNumber: string,
    createdTime: dateTime
}
```

## `Transaction`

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

| Function Name                         | Argument                                     | return value      |
| ------------------------------------- | -------------------------------------------- | ----------------- |
| searchAdminUsers                      | communityName (optional)                     | listOf UserObject |
| searchUnvalidatedUsers(except admins, banned) | communityName (optional                      | listOf UserObject |
| numOfValidatedUsers (except admins,banned)   | communityName (optional)                     | int               |
| numOfUnvalidatedUsers (except admins,banned) | communityName (optional)                     | int               |
| getUser                               | `email`                                      | UserObj           |
| createUser                            | all of UserObj's properties                  | UserObj           |
| createAdminUser                       | all of UserObj's properties (except `admin`) | UserObj           |
| patchUser                             | `email`, any of the properties of UserObj    | UserObj           |
| updateUserImage                       | `email, userImageBinary`                     | None              |
| deleteUser                            | `email`                                      | None              |
| validateUser                          | `email`                                      | UserObject        |
| banUser                               | `email`                                      | UserObject        |
| promoteToManager                      | `email`                                      | UserObject        |
| signIn                                | `email, password`                            | UserObject        |
| getCurrentCredit                      | `email`                                      | int               |

## Cart
| Function Name                         | Argument                                     | return value      |
| ------------------------------------- | -------------------------------------------- | ----------------- |
| getUserCarts                     | `userEmail`                                      | listOf CartObj               |
| createCart | all of CartObj's properties (except id, createTime) | CartObj| 
| deleteCart| id | none|
| getCart| id | CartObj|
| numOfCartsForUser| userEmail | int| 
| addItemsToCart| id, listOf(itemId, count) | CartObj|
| updateItemCount| id, itemId, count | CartObj|
| deleteItemFromCart|  id, itemId |CartObj|


## Order

| Function Name     | Argument                                                | return value    |
| ----------------- | ------------------------------------------------------- | --------------- |
| createOrder       | all Of Properties of OrderObj except `id`               | OrderObj        |
| patchOrder        | `id`, any of the intended properties of OrderObj        | OrderObj        |
| getOrder          | `id`                                                    | OrderObj        |
| changeOrderStatus| `id, status` | OrderObj|
| getOrdersOfBuyer  | `buyerEmail, limit(int), page(int), reversed(boolean)`  | listOf OrderObj |
| getOrdersOfSeller | `sellerEmail, limit(int), page(int), reversed(boolean)` | listOf OrderObj |

## Item

| Function Name      | Argument                                                              | return value   |
| ------------------ | --------------------------------------------------------------------- | -------------- |
| createItem         | all Of ItemObj except id and imageURL                                 | ItemObj        |
| patchItem          | any of ItemObj except id and imageURL                                 | ItemObj        |
| updateItemImage    | `id, imageBinary`                                                     | None           |
| getItem            | `id`                                                                  | ItemObj        |
| deleteItem         | `id`                                                                  | None           |
| itemsOfCategory    | `category, limit, page, reversed(boolean), communityName`             | listOf ItemObj |
| itemsOfSubCategory | `subCategoryName, limit, page, reversed(boolean), communityName`      | listOf ItemObj |
| newestItems        | `limit, communityName, category (optional)`                           | listOf ItemObj |
| itemsOfUser        | `limit, page, userEmail, reversed(boolean)`                           | listOf ItemObj |
| searchItem         | `searchKeyword, category (optional),subCategoryName (optional), limit, page, communityName (optional)` | listOf ItemObj |

## Transaction & Balance

| Function Name             | Argument                                                  | return value           |
| ------------------------- | --------------------------------------------------------- | ---------------------- |
| createTransaction         | `senderEmail, receiverEmail, creditUnit,transactionToken` | TransactionObj         |
| getTransaction            | `id`                                                      | TransactionObj         |
| getTransactionsOfUser     | `userEmail, limit, page,reversed(boolean)`                | list of TransactionObj |
| adminAddCreditToUser      | `receiverEmail, adminEmail,creditUnit`                    | int(currentCredit)     |
| adminDeductCreditFromUser | `senderEmail, adminEmail, credit`                         | int (currentCredit)    |

## Feedback

| Function Name          | Argument                     | return value        |
| ---------------------- | ---------------------------- | ------------------- |
| createFeedback         | all of FeedbackObj except id | FeedbackObj         |
| getAverageRatingOfUser | `userEmail`                  | int                 |
| getFeedback            | `feedbackID`                 | FeedbackObj         |
| getFeedbacksOfItem   | `itemId`                  | list of FeedbackObj |
| getFeedbacksOfUser     | `userEmail`                  | list of FeedbackObj |
| getFeedbacksOfRater    | `raterEmail`                 | list of FeedbackObj |
