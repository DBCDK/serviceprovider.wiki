# /Libraries


```json
"agencyName": "Roskilde Bibliotekerne",
```

Agency nane
```json
"agencyId": "726500",
```

Agency ID is the numeric part of the ISIL number (String)
```json
"agencyType": "Folkebibliotek",
```

Agency type:
* "Folkebibliotek"	Public library
* "Forskningsbibliotek"	Research library
* "Other"

```json
"agencyPNumber": "1003287869",
```
???

>VIP: A.1.d
>P-nummer: Betjeningsstedets og biblioteksvæsnets P-nummer. DBC modtager denne oplysning fra Kulturstyrelsen, og den kan ikke rettes i VIP-basen, men kun ved direkte henvendelse til Kulturstyrelsen, biblioteksregister@kulturstyrelsen.dk.


```json
"branchType": "H",
```

* "H"		Main library
* "b"		Library bus
* "f"		Branch
* "P"		?? "agencyId": "911146"
* "s"		Public school
* "x"		Other

```json
            "branchName": [
                "Gundsømagle Bibliotek"
            ],
            "branchShortName": [
                "Gundsømagle"
            ],
```
Full branch name and short name

```json
            "registrationFormUrl": "https://www.roskildebib.dk/gatewayf/registration/information",
            "registrationFormUrlText": "Bliv låner",
```
Create user account

```json
            "openingHours": [
                "Mandag-fredag kl.10-19\r\nlørdag kl. 10-14\r\nsøndage i vinterhalvåret 12-16\r\nSe bogbussens åbningstider på www.roskildebib.dk",
                "Open:\r\nMonday-Friday 10am-7pm\r\nSaturday 10am-2pm\r\nIn the winter months from the 15th of September to the 15th of  April also Sundays 12-4pm\r\n\r\nThe mobile library's times can be found at www.roskildebib.dk"
            ],
```


```json
            "temporarilyClosed": "0",
```


```json
            "pickupAllowed": "1",
```

```json
            "isOclcRsLibrary": "0",
```


```json
            "stateAndUniversityLibraryCopyService": "1",
```


```json
            "geolocation": {
                "latitude": "55.64191",
                "longitude": "12.087845"
            },
```
Geolocation of branch (NOT mandatory)

```json
            "orderParameters": [
                "cpr",
                "pincode",
                "email"
            ]
```

Minimum user information provided with an order



Full example of Agency ID: "726500"
```json
{
    "statusCode": 200,
    "data": [
        {
            "agencyName": "Roskilde Bibliotekerne",
            "agencyId": "726500",
            "agencyType": "Folkebibliotek",
            "agencyEmail": "adm@roskilde.dk",
            "agencyPhone": "46 31 50 00",
            "agencyFax": "46 31 50 80",
            "agencyCvrNumber": "29189404",
            "agencyPNumber": "1003287869",
            "branchId": "726500",
            "branchType": "H",
            "branchName": [
                "Roskilde Bibliotek",
                "Roskilde Libraries"
            ],
            "branchShortName": [
                "Roskilde Bibliotekerne",
                "Roskilde Libraries"
            ],
            "branchPhone": "46 31 50 00",
            "branchEmail": "voksen@roskildebib.dk",
            "branchIsAgency": "0",
            "postalAddress": "Dronning Margrethes Vej 14 Postbox 229",
            "postalCode": "4000",
            "city": "Roskilde",
            "isil": "DK-726500",
            "branchCatalogueUrl": "https://www.roskildebib.dk/search",
            "lookupUrl": "https://www.roskildebib.dk/search/ting/",
            "branchWebsiteUrl": "https://www.roskildebib.dk",
            "serviceDeclarationUrl": "https://www.roskildebib.dk/node/456",
            "registrationFormUrl": "https://www.roskildebib.dk/gatewayf/registration/information",
            "registrationFormUrlText": "Bliv låner",
            "userStatusUrl": "https://www.roskildebib.dk/",
            "librarydkSupportEmail": "voksen@roskilde.dk",
            "librarydkSupportPhone": "46 31 50 75",
            "openingHours": [
                "Mandag-fredag kl.10-19\r\nlørdag kl. 10-14\r\nsøndage i vinterhalvåret 12-16\r\nSe bogbussens åbningstider på www.roskildebib.dk",
                "Open:\r\nMonday-Friday 10am-7pm\r\nSaturday 10am-2pm\r\nIn the winter months from the 15th of September to the 15th of  April also Sundays 12-4pm\r\n\r\nThe mobile library's times can be found at www.roskildebib.dk"
            ],
            "temporarilyClosed": "0",
            "illOrderReceiptText": [
                "Bestillingen er gennemført. Biblioteket sender besked når materialet kan afhentes.",
                "Reservation completed. The library will send a message when the material can be picked up"
            ],
            "pickupAllowed": "1",
            "dropOffBranch": "726500",
            "dropOffName": "Roskilde Bibliotek",
            "lastUpdated": "2017-07-21T00:00:00+02:00",
            "isOclcRsLibrary": "0",
            "stateAndUniversityLibraryCopyService": "1",
            "geolocation": {
                "latitude": "55.64191",
                "longitude": "12.087845"
            },
            "orderParameters": [
                "cpr",
                "pincode",
                "email"
            ]
        },
        {
            "agencyName": "Roskilde Bibliotekerne",
            "agencyId": "726500",
            "agencyType": "Folkebibliotek",
            "agencyEmail": "adm@roskilde.dk",
            "agencyPhone": "46 31 50 00",
            "agencyFax": "46 31 50 80",
            "agencyCvrNumber": "29189404",
            "agencyPNumber": "1003287869",
            "branchId": "726501",
            "branchType": "b",
            "branchName": [
                "Bogbussen"
            ],
            "branchShortName": [
                "Roskilde Bogbus"
            ],
            "branchPhone": "46 31 50 00",
            "branchEmail": "bogbus@roskildebib.dk",
            "branchIsAgency": "0",
            "postalAddress": "Dronning Margrethes Vej 14\r\nPostbox 229",
            "postalCode": "4000",
            "city": "Roskilde",
            "isil": "DK-726501",
            "branchCatalogueUrl": "https://www.roskildebib.dk/search",
            "lookupUrl": "https://www.roskildebib.dk/search/ting/",
            "branchWebsiteUrl": "https://www.roskildebib.dk",
            "serviceDeclarationUrl": "https://www.roskildebib.dk/node/456",
            "userStatusUrl": "https://www.roskildebib.dk/",
            "openingHours": [
                "Se bogbussens køreplan: \r\n<a href=\"https://www.roskildebib.dk/web/arena/detail?p_p_id=articleDetail_WAR_arenaportlets&p_p_lifecycle=1&p_p_state=normal&p_p_mode=view&p_p_col_id=column-2&p_p_col_count=3&search_item_id=8a0ca105-3e99e499-013e-9dda7a54-006f%3AArticle%3A0\" TARGET=\"_blank\">klik her</a>"
            ],
            "temporarilyClosed": "0",
            "illOrderReceiptText": [
                "Bestillingen er gennemført. Biblioteket sender besked når materialet kan afhentes.",
                "Reservation completed. The library will send a message when the material can be picked up"
            ],
            "pickupAllowed": "1",
            "dropOffBranch": "726500",
            "dropOffName": "Roskilde Bibliotek",
            "lastUpdated": "2017-07-21T00:00:00+02:00",
            "isOclcRsLibrary": "0",
            "stateAndUniversityLibraryCopyService": "1",
            "geolocation": {
                "latitude": "55.64191",
                "longitude": "12.087845"
            },
            "orderParameters": [
                "cpr",
                "pincode",
                "email"
            ]
        },
        {
            "agencyName": "Roskilde Bibliotekerne",
            "agencyId": "726500",
            "agencyType": "Folkebibliotek",
            "agencyEmail": "adm@roskilde.dk",
            "agencyPhone": "46 31 50 00",
            "agencyFax": "46 31 50 80",
            "agencyCvrNumber": "29189404",
            "agencyPNumber": "1003287869",
            "branchId": "726502",
            "branchType": "f",
            "branchName": [
                "Jyllinge Bibliotek"
            ],
            "branchShortName": [
                "Jyllinge Bibliotek"
            ],
            "branchPhone": "46 31 82 30",
            "branchEmail": "bibnord@roskilde.dk",
            "branchIsAgency": "0",
            "postalAddress": "Bygaden 19 Box 63",
            "postalCode": "4040",
            "city": "Jyllinge",
            "isil": "DK-726502",
            "branchCatalogueUrl": "https://www.roskildebib.dk/search",
            "lookupUrl": "https://www.roskildebib.dk/search/ting/",
            "branchWebsiteUrl": "https://www.roskildebib.dk",
            "serviceDeclarationUrl": "https://www.roskildebib.dk/node/456",
            "userStatusUrl": "https://www.roskildebib.dk/",
            "librarydkSupportEmail": "voksen@roskilde.dk",
            "librarydkSupportPhone": "46 31 50 75",
            "openingHours": [
                "Med personale:\r\nMandag 14:00-19:00\r\nTirsdag   10:00-16:00\r\nOnsdag   14:00-19:00\r\nTorsdag  14:00-19:00\r\nFredag    10:00-16:00\r\nLørdag    10:00-14:00\r\n\r\nUden personale:\r\nMandag   7:00-14:00 og 19:00-22:00\r\nTirsdag    7:00-10:00 og 16:00-22:00\r\nOnsdag    7:00-14:00 og 19:00-22:00   \r\nTorsdag    7:00-14:00 og 19:00-22:00  \r\nFredag     7:00-10:00 og 16:00-22:00   \r\nLørdag     7:00-10:00 og 14:00-16:00\r\nSøndag    7:00-16:00",
                "With staff:\r\nMonday  14:00-19:00\r\nTuesday  10:00-16:00\r\nWednesday   14:00-19:00\r\nThursday  14:00-19:00\r\nFriday       10:00-16:00\r\nSaturday    10:00-14:00\r\n\r\nWithout staff:\r\nMonday   7:00-14:00 and 19:00-22:00\r\nTuesday    7:00-10:00 and 16:00-22:00\r\nWednesday 7:00-14:00 and 19:00-22:00   \r\nThursday 7:00-14:00 and 19:00-22:00  \r\nFriday    7:00-10:00 and 16:00-22:00   \r\nSaturday  7:00-10:00 and 14:00-16:00\r\nSunday    7:00-16:00"
            ],
            "temporarilyClosed": "0",
            "illOrderReceiptText": [
                "Bestillingen er gennemført. Biblioteket sender besked når materialet kan afhentes.",
                "Reservation completed. The library will send a message when the material can be picked up"
            ],
            "pickupAllowed": "1",
            "dropOffBranch": "726500",
            "dropOffName": "Roskilde Bibliotek",
            "lastUpdated": "2017-07-21T00:00:00+02:00",
            "isOclcRsLibrary": "0",
            "stateAndUniversityLibraryCopyService": "1",
            "geolocation": {
                "latitude": "55.748496",
                "longitude": "12.110293"
            },
            "orderParameters": [
                "cpr",
                "pincode",
                "email"
            ]
        },
        {
            "agencyName": "Roskilde Bibliotekerne",
            "agencyId": "726500",
            "agencyType": "Folkebibliotek",
            "agencyEmail": "adm@roskilde.dk",
            "agencyPhone": "46 31 50 00",
            "agencyFax": "46 31 50 80",
            "agencyCvrNumber": "29189404",
            "agencyPNumber": "1003287869",
            "branchId": "726503",
            "branchType": "f",
            "branchName": [
                "Gundsømagle Bibliotek"
            ],
            "branchShortName": [
                "Gundsømagle"
            ],
            "branchPhone": "46 31 81 10",
            "branchEmail": "bibnord@roskilde.dk",
            "branchIsAgency": "0",
            "postalAddress": "Rosentorvet 8\r\nGundsømagle",
            "postalCode": "4000",
            "city": "Roskilde",
            "isil": "DK-726503",
            "branchCatalogueUrl": "https://www.roskildebib.dk/search",
            "lookupUrl": "https://www.roskildebib.dk/search/ting/",
            "branchWebsiteUrl": "https://www.roskildebib.dk",
            "serviceDeclarationUrl": "https://www.roskildebib.dk/node/456",
            "userStatusUrl": "https://www.roskildebib.dk/",
            "librarydkSupportEmail": "voksen@roskilde.dk",
            "librarydkSupportPhone": "46 31 50 75",
            "openingHours": [
                "Med personale:\r\nTirsdag  10:00-16:00\r\nTorsdag 13:00-19:00\r\n\r\nUden personale:\r\nMandag   7:00-22:00 \r\nTirsdag    7:00-10:00 og 16:00-22:00\r\nOnsdag    7:00-22:00    \r\nTorsdag    7:00-13:00 og 19:00-22:00  \r\nFredag     7:00-22:00    \r\nLørdag og søndag: 7:00-16:00",
                "With staff:\r\nTuesday  10:00-16:00\r\nThursday 13:00-19:00\r\n\r\nWithout staff:\r\nMonday     7:00-22:00 \r\nTuesday    7:00-10:00 and 16:00-22:00\r\nWednesday 7:00-22:00    \r\nThursday 7:00-13:00 and 19:00-22:00  \r\nFriday     7:00-22:00    \r\nSaturday and Sunday  7:00-16:00"
            ],
            "temporarilyClosed": "0",
            "illOrderReceiptText": [
                "Bestillingen er gennemført. Biblioteket sender besked når materialet kan afhentes.",
                "Reservation completed. The library will send a message when the material can be picked up"
            ],
            "pickupAllowed": "1",
            "dropOffBranch": "726500",
            "dropOffName": "Roskilde Bibliotek",
            "lastUpdated": "2017-07-21T00:00:00+02:00",
            "isOclcRsLibrary": "0",
            "stateAndUniversityLibraryCopyService": "1",
            "geolocation": {
                "latitude": "55.7371036",
                "longitude": "12.1489658"
            },
            "orderParameters": [
                "cpr",
                "pincode",
                "email"
            ]
        },
        {
            "agencyName": "Roskilde Bibliotekerne",
            "agencyId": "726500",
            "agencyType": "Folkebibliotek",
            "agencyEmail": "adm@roskilde.dk",
            "agencyPhone": "46 31 50 00",
            "agencyFax": "46 31 50 80",
            "agencyCvrNumber": "29189404",
            "agencyPNumber": "1003287869",
            "branchId": "726504",
            "branchType": "f",
            "branchName": [
                "Ågerup Bibliotek"
            ],
            "branchShortName": [
                "Ågerup Bibliotek"
            ],
            "branchPhone": "46 31 81 07",
            "branchEmail": "bibnord@roskilde.dk",
            "branchIsAgency": "0",
            "postalAddress": "Gundsølillevej 2 Ågerup",
            "postalCode": "4000",
            "city": "Roskilde",
            "isil": "DK-726504",
            "branchCatalogueUrl": "https://www.roskildebib.dk/search",
            "lookupUrl": "https://www.roskildebib.dk/search/ting/",
            "branchWebsiteUrl": "https://www.roskildebib.dk",
            "serviceDeclarationUrl": "https://www.roskildebib.dk/node/456",
            "userStatusUrl": "https://www.roskildebib.dk/",
            "librarydkSupportEmail": "voksen@roskilde.dk",
            "librarydkSupportPhone": "46 31 50 75",
            "openingHours": [
                "Med personale:\r\nTirsdag  13:00-19:00\r\nTorsdag 10:00-16:00\r\n\r\nUden personale:\r\nMandag   7:00-22:00 \r\nTirsdag    7:00-13:00 og 19:00-22:00\r\nOnsdag    7:00-22:00    \r\nTorsdag    7:00-10:00 og 16:00-22:00  \r\nFredag     7:00-22:00    \r\nLørdag og søndag: 7:00-16:00",
                "With staff:\r\nTuesday  13:00-19:00\r\nThursday 10:00-16:00\r\n\r\nWithout staff:\r\nMonday     7:00-22:00 \r\nTuesday    7:00-13:00 and 19:00-22:00\r\nWednesday 7:00-22:00    \r\nThursday 7:00-10:00 and 16:00-22:00  \r\nFriday     7:00-22:00    \r\nSaturday and Sunday  7:00-16:00"
            ],
            "temporarilyClosed": "0",
            "illOrderReceiptText": [
                "Bestillingen er gennemført. Biblioteket sender besked når materialet kan afhentes.",
                "Reservation completed. The library will send a message when the material can be picked up"
            ],
            "pickupAllowed": "1",
            "dropOffBranch": "726500",
            "dropOffName": "Roskilde Bibliotek",
            "lastUpdated": "2017-07-21T00:00:00+02:00",
            "isOclcRsLibrary": "0",
            "stateAndUniversityLibraryCopyService": "1",
            "geolocation": {
                "latitude": "55.693047",
                "longitude": "12.1608129"
            },
            "orderParameters": [
                "cpr",
                "pincode",
                "email"
            ]
        },
        {
            "agencyName": "Roskilde Bibliotekerne",
            "agencyId": "726500",
            "agencyType": "Folkebibliotek",
            "agencyEmail": "adm@roskilde.dk",
            "agencyPhone": "46 31 50 00",
            "agencyFax": "46 31 50 80",
            "agencyCvrNumber": "29189404",
            "agencyPNumber": "1003287869",
            "branchId": "726505",
            "branchType": "f",
            "branchName": [
                "Viby Bibliotek",
                "Viby Sj. Library"
            ],
            "branchShortName": [
                "Viby Sj. Bibliotek",
                "Viby Sj. Library"
            ],
            "branchPhone": "46 31 73 72",
            "branchEmail": "bibsyd@roskildebib.dk",
            "branchIsAgency": "0",
            "postalAddress": "Tofthøjvej 11",
            "postalCode": "4130",
            "city": "Viby Sj.",
            "isil": "DK-726505",
            "branchCatalogueUrl": "https://www.roskildebib.dk/search",
            "lookupUrl": "https://www.roskildebib.dk/search/ting/",
            "branchWebsiteUrl": "https://www.roskildebib.dk",
            "serviceDeclarationUrl": "https://www.roskildebib.dk/node/456",
            "userStatusUrl": "https://www.roskildebib.dk/",
            "librarydkSupportEmail": "voksen@roskilde.dk",
            "librarydkSupportPhone": "46 31 50 75",
            "openingHours": [
                "Med personale:\r\nMandag 14:00-19:00\r\nTirsdag   10:00-16:00\r\nOnsdag   14:00-19:00\r\nFredag    10:00-16:00\r\nLørdag    10:00-14:00\r\n\r\nUden personale:\r\nMandag   7:00-14:00 og 19:00-22:00\r\nTirsdag    7:00-10:00 og 16:00-22:00\r\nOnsdag    7:00-14:00 og 19:00-22:00   \r\nTorsdag    7:00-22:00 \r\nFredag     7:00-10:00 og 16:00-22:00   \r\nLørdag     7:00-10:00 og 14:00-16:00\r\nSøndag    7:00-16:00",
                "With staff:\r\nMonday  14:00-19:00\r\nTuesday  10:00-16:00\r\nWednesday   14:00-19:00\r\nFriday       10:00-16:00\r\nSaturday    10:00-14:00\r\n\r\nWithout staff:\r\nMonday   7:00-14:00 and 19:00-22:00\r\nTuesday    7:00-10:00 and 16:00-22:00\r\nWednesday 7:00-14:00 and 19:00-22:00   \r\nThursday 7:00-22:00  \r\nFriday    7:00-10:00 and 16:00-22:00   \r\nSaturday  7:00-10:00 and 14:00-16:00\r\nSunday    7:00-16:00"
            ],
            "temporarilyClosed": "0",
            "illOrderReceiptText": [
                "Bestillingen er gennemført. Biblioteket sender besked når materialet kan afhentes.",
                "Reservation completed. The library will send a message when the material can be picked up"
            ],
            "pickupAllowed": "1",
            "dropOffBranch": "726500",
            "dropOffName": "Roskilde Bibliotek",
            "lastUpdated": "2017-07-21T00:00:00+02:00",
            "isOclcRsLibrary": "0",
            "stateAndUniversityLibraryCopyService": "1",
            "geolocation": {
                "latitude": "55.547563",
                "longitude": "12.02673"
            },
            "orderParameters": [
                "cpr",
                "pincode",
                "email"
            ]
        },
        {
            "agencyName": "Roskilde Bibliotekerne",
            "agencyId": "726500",
            "agencyType": "Folkebibliotek",
            "agencyEmail": "adm@roskilde.dk",
            "agencyPhone": "46 31 50 00",
            "agencyFax": "46 31 50 80",
            "agencyCvrNumber": "29189404",
            "agencyPNumber": "1003287869",
            "branchId": "726506",
            "branchType": "f",
            "branchName": [
                "Gadstrup Bibliotek",
                "Gadstrup Library"
            ],
            "branchShortName": [
                "Gadstrup",
                "Gadstrup Library"
            ],
            "branchPhone": "46 31 85 34",
            "branchEmail": "bibsyd@roskilde.dk",
            "branchIsAgency": "0",
            "postalAddress": "Nyvej 40",
            "postalCode": "4621",
            "city": "Gadstrup",
            "isil": "DK-726506",
            "branchCatalogueUrl": "https://www.roskildebib.dk/search",
            "lookupUrl": "https://www.roskildebib.dk/search/ting/",
            "branchWebsiteUrl": "https://www.roskildebib.dk",
            "serviceDeclarationUrl": "https://www.roskildebib.dk/node/456",
            "userStatusUrl": "https://www.roskildebib.dk/",
            "librarydkSupportEmail": "voksen@roskilde.dk",
            "librarydkSupportPhone": "46 31 50 75",
            "openingHours": [
                "Med personale:\r\nTirsdag  13:00-19:00\r\nTorsdag 10:00-16:00\r\n\r\nUden personale:\r\nMandag   7:00-22:00 \r\nTirsdag    7:00-13:00 og 19:00-22:00\r\nOnsdag    7:00-22:00    \r\nTorsdag    7:00-10:00 og 16:00-22:00  \r\nFredag     7:00-22:00    \r\nLørdag og søndag: 7:00-16:00",
                "With staff:\r\nTuesday  13:00-19:00\r\nThursday 10:00-16:00\r\n\r\nWithout staff:\r\nMonday     7:00-22:00 \r\nTuesday    7:00-13:00 and 19:00-22:00\r\nWednesday 7:00-22:00    \r\nThursday 7:00-10:00 and 16:00-22:00  \r\nFriday     7:00-22:00    \r\nSaturday and Sunday  7:00-16:00"
            ],
            "temporarilyClosed": "0",
            "illOrderReceiptText": [
                "Bestillingen er gennemført. Biblioteket sender besked når materialet kan afhentes.",
                "Reservation completed. The library will send a message when the material can be picked up"
            ],
            "pickupAllowed": "1",
            "dropOffBranch": "726500",
            "dropOffName": "Roskilde Bibliotek",
            "lastUpdated": "2017-07-21T00:00:00+02:00",
            "isOclcRsLibrary": "0",
            "stateAndUniversityLibraryCopyService": "1",
            "geolocation": {
                "latitude": "55.573022",
                "longitude": "12.09189"
            },
            "orderParameters": [
                "cpr",
                "pincode",
                "email"
            ]
        }
    ],
    "timings": {
        "total": 76,
        "external": 0
    }
}
```

