# DataStructure

`User`
```json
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
```json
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
```json
{
    id: string,
    name: string
}
```
`Item`
```json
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
```json
{
    id: string,
    name: string,
    username: string(foreign key)
}
```
`Feedback`
```json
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
```json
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
```json
{
    id: string,
    senderID: string,
    receiverID: string,
    time: dateTime,
    creditUnit: int
}
```