# DataStructure

`User`
```
{
    email: string,
    address: string,
    password: string(hashed?),
    username: string,
    phoneNumber: string,
    communityId: string,
    country: string,
    admin: boolean,
    registerTime: DateTime,
    firstName: string,
    lastName: string,
    birthday: Date,
    userImage: binary?url?,
    validateStatus: boolean,
    validateTime: DateTime,
    balance: int,
    SuperAdmin: boolean,
    addressID: string

}
```
`Address`
```
{
    id: string,
    address: string,
    city: string,
    province/state: string,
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
    image: binary?url?,
    price: float,
    stock: int,
    description: string,
    discount: float,
    subCategory: subCategoryID,
    username: string (foreign key)
}
```
`SubCategory`
```
{
    id: string,
    name: string,
    username: string(foreign key)
}
```
`Feedback`
```
{
    id: id,
    itemID: string,
    userID: string,
    rating: int,
    createdTime: dateTime,
    description: string
}
```
`Order`
```
{
    buyerID: string,
    sellerID: string,
    itemID: string,
    quantity: int,
    status: string,
    transactionID: string
}
```
`Transaction`
```
{
    id: string,
    senderID: string,
    receiverID: string,
    time: dateTime,
    creditUnit: int
}
```