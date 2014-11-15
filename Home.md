Rules (in design)
=================

Anonymous party *aka* passive proxy (e.g. Agorae, Dolomite...)
--------------------------------------------------------------

```javascript
{"object":"*", "verb":"*"}
```

Read only (e.g. Argos)
----------------------

```javascript
{"object":"/e171d92c4dbce38435d63c5cf309c897", "verb":["GET", "HEAD"]}
```

To be put before `"object":"*"` rules.

Implied:
- Same object, **other verbs** (write) -> `405`

Open community (e.g. Argos)
---------------------------

```javascript
{"object":"*", "verb":["POST", "PUT", "DELETE"], "subject":"*"},
{"object":"*", "verb":["GET", "HEAD"]}
```

Implied by the first rule:
- Same object (all), same verb, **no subject** -> `401`