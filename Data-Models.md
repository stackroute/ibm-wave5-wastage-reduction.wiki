Data Models:

Registration
Restaurant 
{
    restaurantId:String
    username:String
    password:String
    restaurantName:String
    certificateNo:String
    phoneNo:int
    address:String
}

Charity
{
    charityId:String
    username:String
    password:String
    charityName:String
    certificateNo:String
    phoneNo:int
    address:String
}

Delivery Boy
{
    name:String
    address:String
    age:int
    phoneNo:int
    languagesKnown:String
    licenceNo:String
    username:String
    password:String
}

JWT Authentication
{
    id:String
    username:String
    password:String
}

Address
{
    line1:String
    line2:String
    pincode:int
}

Certificate
{
    certificateNo:String
    image:image
}