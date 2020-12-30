# DataStructure

`User`
```
{
    email: string(unique),
    password: string(hashed?),
    username: string(unique),
    phoneNumber: string,
    communityID: string,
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
`Community`
```
{
    id: string,
    name: string
}
```
`Item`
```
{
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
    taxPrice: int,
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
