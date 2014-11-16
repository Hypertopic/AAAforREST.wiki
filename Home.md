Rules (in design)
=================

Anonymous *aka* "passive proxy"
-------------------------------

```javascript
verb:"*", subject:null
```

Read only
---------

```javascript
verb:["GET", "HEAD"], subject:null
```

Implied:
- Same object, **other verbs** (write) -> `405`

Note:
- Precedence of `object:"{uri}"` over `object:"*"` rules.

Community
---------

```javascript
verb:"*", subject:"*"
```

Implied:
- Same object, same verb, **no subject** -> `401`

Public
---------

```javascript
verb:["GET", "HEAD"], subject:null
```

Private
-------

```javascript
{"object":"/text/IF14/cd48c7fdc83cb4ab1a61f574a6cc7f80", "verb":"*", "subject":"sophie"},
```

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

Examples
========

AGORAE, DOLOMITE (anonymous)
----------------------------

```javascript
{object:"*", verb:"*"}
```

ARGOS (read-only + community + public)
--------------------------------------

```javascript
{object:"/e171d92c4dbce38435d63c5cf309c897", verb:["GET", "HEAD"]},
{object:"*", verb:"*", subject:"*"},
{object:"*", verb:["GET", "HEAD"]}
```

CASSANDRE (private + shared + community + public)
-------------------------------------------------

