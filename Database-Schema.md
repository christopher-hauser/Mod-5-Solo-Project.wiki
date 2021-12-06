[[https://github.com/christopher-hauser/Mod-5-Solo-Project/blob/main/Airbnb-Clone-DB-Schema2.JPG]]

## ```users```

| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id      | int| not null, primary key|
| username | varchar | not null |
| firstName      | varchar     |   not null    |
| lastName | varchar    |  not null   |
| email | varchar | not null, unique |
| hashedPassword | varchar | not null | 
| host | boolean | not null |
| guest | boolean | not null | 
| profileImg | varchar | not null | 

## ```spots```
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id | int | not null, primary key | 
| hostId | int | not null, references Users.id | 
| description | varchar | not null |
| address | address| not null |
| city| city | not null |
| state | state | not null |
| pricePerNight | int | |
| bedrooms | int | not null |
| beds| int | not null |
| bathrooms | int| not null |
| amenities| varchar |  |
| rating | int |  |
| coverImg | varchar | |
| otherImages | varchar | |

## ```reviews```
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id | int | not null, primary key | 
| guestId | int | not null, references Users.id |
| spotId | int | not null, references Spots.id |
| bookingId | int | not null, references Bookings.id |
| userRating | int | not null |

## ```bookings```
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id | int | not null, primary key | 
| spotId | int | not null, references Spots.id | 
| hostId | int | not null, references Spots.hostId | 
| guestId | int | not null, references Users.id (from currently logged in user) |
| numberOfGuests | int | not null |
| startDate | datetime | not null |
| endDate | datetime | not null |

## ```images```
| column name   | data type     | details  |
| ------------- |:-------------:| --------:|
| id | int | not null, primary key | 
| userId | int | not null, references Users.id |
| spotId | int | not null, references Spots.id |