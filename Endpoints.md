# End-points in Open Platform

* [Client Authentification](#client-authentification)
  * [Anonymous user](#anonymous-user)
  * [Authenticated user](#authenticated-user)
* [CMS/](#cms)
  * [CMS/news](#cmsnews)
  * [CMS/library](#cmslibrary)
  * [CMS/events](#cmsevents)
* [Community/](#community)
* [Libraries](#libraries)
* [Order](#order)
  * [Order/availability](#orderavailability)
  * [Order/order](#orderorder)
* [Recommend](#recommend)
  * [Recommend/recommend](#recommendrecommend)
  * [Recommend/rank](#recommendrank)
* [Search](#search)
  * [Search/facets](#searchfacets)
  * [Search/search](#searchsearch)
  * [Search/work](#searchwork)
* [Status/](#status)
  * [Status/user](#statususer)
  * [Status/renew](#statusrenew)

***
# Client Authentification
## Anonymous user
## Authenticated user


# CMS/
/cms requsts information from [DDB CMS](Library-terminology#ddbcms) websites with active [Ding Mobile Search module](Library-terminologyding-mobile-search).
End-points available are:


| End-points | Description |
| --- | --- |
|news		| Lists in news section of OPAC |
|events		| Events at a specific library or branch |
|library	| Opening hours in calendar form |

## CMS/news

## CMS/library
Use this as a primary source for Opening hours and use /[libraries](#libraries) as fall back.
Only libraries using [DDB CMS](Library-terminology#ddbcms) and have activated the (Ding Search Mobile)[Library-terminology#dingsearchmobile]-module will provide data via the /cms endpoint.

## CMS/events


# Community/

# Libraries
/libraries returns a list of Danish libraries (public as well as educational and research) and # branches # .

List can be limited to a single library (including branches) or even one specific branch.

List contains name, address geolocation, links to [OPAC](Library-terminology#opac), user signup,  general opening hours

# Order
## Order/availability
## Order/order
/order is an end point for [ordering](Library-terminology#order) a specific title for delivery at any given branch. This requires that the user has already signed up at the library. Orders can be canceled using the very sam end-point and using the delete flag in combination with an order number.  Order numbers on active orders can be retrived fron /Status/user .


# Recommend
## Recommend/recommend
## Recommend/rank

# Search
Query is an logical combination of arguments and operators relating the arguments.
Queries are structured in [CQL](Library-terminology#cql) and references to the index structures in # the Danbib well #


## Search/facets
/facets will given a list of PIDs return a structured list of facets grow the works (# creators #, keywords, languages, periods)

## Search/search
Given a query with one or more arguments and logical combinations, # search # will return a list of titles matching. This list has only a rudimentary description is each work. A more detailed description is given by parsing a list of PIDs to [/work](Search-work)

## Search/work

# Status/
## Status/user
/status/user will given a library no an [UID](Library-terminology#uid) return a list of the logged in users active [transactions](Library-terminology#userstatus) like loans, orders/requests, orders ready for pickup (i.e. on-shelf), loans overdue, fees.

Please note that fee is just a total amount. No details are provided. Please refer to the OPAC or contact the library-

## Status/renew
/Status/renew can [renew](Library-terminology#renewloan) one specific loan (with loan number from /status/user) or all active loans.

