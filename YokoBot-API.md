Objective: return the best outfits, can serve different platforms. Warning: not implemented, mostly speculative

## GET
* `/full/stage?<#>` will get the guide for a specific stage with full wardrobe. Examples:
  + `/full/stage?s1-3` for stage 1-3
  + `/full/stage?s3-s2` for side quest 2 in chapter/act 3
  + `/full/stage?goldenodeum` for arena quest Golden Odeum
  + `/full/stage?emb4` for stage 4 in Elves' Moon Ball. Past quests will be maintained after the event; any deprecated stages will be documented carefully. Note: to maintain a clean front page, perhaps an `Archived` section for old stages can be kept.


## POST
* `/full/custom` will get the guide for a custom configuration of scoring attributes assuming whole wardrobe is used.
```json
{
"pure":true,
"simple":true,
...
"pureweight": 1,
"simpleweight": 3,
...
"tags":["CHNCL", "GOTHIC"]
}
```
Note that in the attribute weight sections (e.g. `"pureweight":1`), 1 corresponds to low, 2 to medium, 3 to high.

* `/partial/stage?<#>` Gets guide for preset stage with custom wardrobe specified by
```json
{
"hair": [1,3,4,5,6],
...
"makeup": [3,30]
}
```
* `/partial/custom` Gets guide for custom stage with custom wardrobe. 
```json
{
"stage": {"pure":true...},
"wardrobe": { "hair1":true,...}
}
```
## Response:
A json object listing the ideal order.
```json
{
"hair": [33, 23, 44 ...],
...
"accessories": [203,204...],
"makeup": [3,15,12 ...]
}
```
Accessories are *not* split into subcategories. Consider creating a different query that does specifically retrieve only one category of items. This is effectively a special case of `/partial/custom`, though.
