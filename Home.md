Rules (in design)
=================

Anonymous party
---------------

```javascript
{"verb":"*", "object":"*"}
```

Read only (e.g. Argos)
----------------------

```javascript
{"verb":["GET", "HEAD"], "object":"/e171d92c4dbce38435d63c5cf309c897"}
```

To be put before `"object":"*"` rules.

Implied:
- Same object, other verbs (write) -> `405`

Open community (e.g. Argos)
---------------------------

```javascript
{"subject":"*", "verb":["POST", "PUT", "DELETE"], "object":"*"}
```

Implied:
- Same object (all), same verb, no subject -> `401`
- Same object, other verbs (read), any subject -> `200` (default proxy) `{"verb":["GET", "HEAD"], "object":"*"}`