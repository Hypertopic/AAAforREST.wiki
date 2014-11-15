Rules (in design)
=================

* AGORAE: anonymous party,
* DOLOMITE: anonymous party,
* ARGOS: read-only + community + public,
* CASSANDRE: private + shared + community + public


Anonymous party *aka* passive proxy
-----------------------------------

```javascript
{"object":"*", "verb":"*"}
```

Read only
---------

```javascript
{"object":"/e171d92c4dbce38435d63c5cf309c897", "verb":["GET", "HEAD"]}
```

Precedence over `"object":"*"` rules.

Implied:
- Same object, **other verbs** (write) -> `405`

Community
---------

```javascript
{"object":"*", "verb":"*", "subject":"*"},
```

Implied:
- Same object (all), same verb, **no subject** -> `401`

Public
---------

```javascript
{"object":"*", "verb":["GET", "HEAD"]}
```

Private
-------

```javascript
{"object":"/text/IF14/cd48c7fdc83cb4ab1a61f574a6cc7f80", "verb":"*", "subject":"sophie"},

Implied:
- Same object, same verb, **other subject** -> `401`

Shared
------

```javascript
{"object":"/text/IF14/cd48c7fdc83cb4ab1a61f574a6cc7f80", "verb":["GET","HEAD"], "subject":"aurelien"}
```

Implied:
- Same object, same verb, **other subject** -> `401`
- Same object, **other verb**, same subject -> `403`
