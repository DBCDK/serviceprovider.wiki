# End-points in Open Platform

* [Client Authentification](#Client-Authentification)
  * [Anonymous user](#Anonymous user)
  * [Authenticated user](#Authenticated-user)
* [CMS/](#CMS-)
  * [CMS/news](#CMS-news)
  * [CMS/library](#CMS-library)
  * [CMS/events](#CMS-events)
* [Community/](#Community-)
* [Libraries](#Libraries)
* [Order](#Order)
  * [Order/availability](#Order-availability)
  * [Order/order](#Order-order)
* [Recommend](#Recommend)
  * [Recommend/recommend](#Recommend-recommend)
  * [Recommend/rank](#Recommend-rank)
* [Search](#Search)
  * [Search/facets](#Search-facets)
  * [Search/search](#Search-search)
  * [Search/work](#Search-work)
* [Status/](#Status-)
  * [Status/user](#Status-user)
  * [Status/renew](#Status-renew)


# Client Authentification
## Anonymous user
## Authenticated user


# CMS/
/cms requsts information from (DDB CMS)[ddb-cms] websites with active (Ding Mobile Search module)[ding-mobile-search].
End-points available are:

| End-points | Description |
| --- | --- |
|news		| Lists in news section of OPAC |
|events		| Events at a specific library or branch |
|library	| Opening hours in calendar form |

## CMS/news

## CMS/library
Use this as a primary source for Opening hours and use /[libraries](#libraries) as fall back.
Only libraries using (DDB CMS)[Library-terminology#ddb-cms] amd have activated the (Ding Search Mobile)[Library-terminology#ding-search-mobile]-module will provide data via the /cms endpoint.

## CMS/events


# Community/

# Libraries
/libraries returns a list of Danish libraries (public as well as educational and research) and # branches # .

List can be limited to a single library (including branches) or even one specific branch.

List contains name, address geolocation, links to [OPAC](Library-terminology#opac), user signup,  general opening hours

# Order
## Order/availability
## Order/order
/order is an end point for (ordering)[order] a specific title for delivery at any given branch. This requires that the user has already signed up at the library. Orders can be canceled using the very sam end-point and using the delete flag in combination with an order number.  Order numbers on active orders can be retrived fron /Status/user .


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
/status/user will given a library no an (UID)[user-id] return a list of the logged in users active (transactions)[user-transactions] like loans, orders/requests, orders ready for pickup (i.e. on-shelf), loans overdue, fees.

Please note that fee is just a total amount. No details are provided. Please refer to the OPAC or contact the library-

## Status/renew
/Status/renew can (renew)[renew-loan] one specific loan (with loan number from /status/user) or all active loans.

