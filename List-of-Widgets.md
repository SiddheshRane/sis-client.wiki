# Widget Roadmap
Planned Widgets for custom types in metadata. Some of these can be used for CRS too.

## GeographicBoundingBox widget

![alpha preview](https://github.com/SiddheshRane/sis-client/raw/master/screenshots/GeographicExtent.png)

This widget visualizes rectangular extent of a `GeographicBoundingBox` on a Mercator projection of world map. 
Uses:
* see the extent of validity
* draw extent on map, as a search parameter for CRS, or for modifying existing metadata
* fine tune coords with spinners

## VerticalExtent

Combine minimum and maximum on a single line.
Now 
![current](https://github.com/SiddheshRane/sis-client/raw/master/screenshots/VerticalExtent.png) 

Proposed  
![proposed](https://github.com/SiddheshRane/sis-client/raw/master/screenshots/VerticalExtent-mock.png)

## CitationDate
Combine date and type in a single cell  
Current  
![proposed](https://github.com/SiddheshRane/sis-client/raw/master/screenshots/CitationDate.png)  
Proposed  
![proposed](https://github.com/SiddheshRane/sis-client/raw/master/screenshots/CitationDate-mock.png)

## ImmutableIdentifier
 
![proposed](https://github.com/SiddheshRane/sis-client/raw/master/screenshots/ImmutableIdentifier-mock.png)  
We combine all the string elements into one cell on the same line as "Identifier". The "authority" field is a `Citation` which has a lot of components and is best kept in the tree format, as a child of Identifier

## OnlineResource

![proposed](https://github.com/SiddheshRane/sis-client/raw/master/screenshots/OnlineResource-mock.png)

## DefaultDimension
Current  
![proposed](https://github.com/SiddheshRane/sis-client/raw/master/screenshots/DefaultDimension.png)  
Proposed  
![proposed](https://github.com/SiddheshRane/sis-client/raw/master/screenshots/DefaultDimension-mock.png)

## Band
Numeric fields will actually be spinners, text field used for illustration
![proposed](https://github.com/SiddheshRane/sis-client/raw/master/screenshots/Band.png)

## Telephone

![proposed](https://github.com/SiddheshRane/sis-client/raw/master/screenshots/Telephone.png)

## Contact, Address, Party

These have mostly string fields, and a lot of them. In default tree view it will look exactly like a form using editable text fields. Some text fields will have formatters for email, URL, phone number etc.

No special widget needed