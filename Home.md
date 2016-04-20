#Booking copycat
- [Description](https://github.com/ozanabuse/wad-project/wiki#description)
- [Domain model](https://github.com/ozanabuse/wad-project/wiki#domain-model)
- [Views](https://github.com/ozanabuse/wad-project/wiki#views)
- [Controllers](https://github.com/ozanabuse/wad-project/wiki#controllers)
- [Services](https://github.com/ozanabuse/wad-project/wiki#services)

##Description

##Domain Model 

- Hibernate, autoincrement PK is inferred if not present, UQ = unique, IDX = index. IB = item based collaborative filtering relevant

###Entities
- Users - requires some useful data for user-based Collaborative Filtering which would give minor help with the item-based cold start (hereinafter refered to as CS) issue.
 - Username (UQ)
 - birthdate (CS)
 - location (CS)
-Locations
 - address
 - lat
 - lng
- Companies
 - Company name (UQ)
- Resorts
 - Company (FK)
 - Name (UQ)
 - Location
 - BANK account details (multiple columns: ASKING help of colleagues!!! what is relevant?)
 - RatingStars
- StandardRoomTypes (IB)
 - RoomType (UQ) (e.g. hotel, motel, etc.)
- Resorts_RoomTypes
 - Resort (FK)
 - StandardRoomType(FK)
 - RoomType (specified by the company, e.g. "lake view")
 - BedsSingle
 - BedsDouble
 - BedsChildren
 - count
- ResortsRoomTypes_Facilities
 - Resort_RoomType(FK;IDX1,2;UQ1)
 - Facility(FK;IDX2;UQ1)
- Facilities (IB)
 - Facility (UQ)
- Rooms
 - Resort(FK) 
 - Resorts_RoomTypes (FK)
 - Room No.
- RoomSchedules
 - Room (FK) 
 - Start date
 - End date
 - State ('reserved' or 'occupied')
- Feedbacks (Business rule: user can give feedback only after buying the service and after start date) (IB)
 - User (FK)
 - Rating (1-10)
 - Comment
 - Resorts_RoomTypes(FK)
 - Date
 - upcount
 - downcount
- Tags (IB)
 - Tagname (UQ)
- Tags_Resorts (IB)
 - Tag (FK; IDX1,2,UQ1)
 - Resort (IDX2,UQ1)
 - upcount
 - downcount
- Feedback_TagsResorts (IB)
 - Feedback (FK)
 - TagsResorts (FK)
 - Value ('upvote','downvote') 
- Users_Feedback (business rule, users who have visited same resort can upvote/downvote user feedback) (IB)
 - User (FK, UQ1)
 - Feedback (FK, UQ1)

##Views

##Controllers

##Services
