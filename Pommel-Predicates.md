Pommel comes with several predicates for use in resourcepacks. 

Item model predicates (pre-1.21.4) are values that range from `0` to `1` and will change item models based on if the value is equal or greater than that value. Simple predicates are simple "if/boolean" checks that are either 0 or 1. Like if the player is holding an item in their offhand or not. Others may be decimal numbers, such as `0.3` as the condition gradually changes. 

When a predicate condition matches, it will change the item model to the specified item model. Note that this has to be an item model, not a texture.

Keep in mind you can also combine predicates together for more complex behavior. See [JSON Examples](url) for more information.
## List of Predicates
***
### pommel:is_held 

Condition whether or not the item is held by an entity in first person or third person. Can be used similarly to change an item to a different model like the vanilla Trident or Spyglass items. 0 if false, 1 if true.

**Value:** 0, 1

### pommel:is_offhand

If item is held in the offhand slot of an entity.

**Value:** 0, 1

### pommel:first_third_person

Whether or not the item is held in first person, or third person. 0.5 if the item is held in first person, 1 if held in third person.

**Value:** 0.5, 1

### pommel:is_misc_entity_holding

If item is being held by Villagers, Witches, Pandas, and Foxes. Will includes any other modded entity that uses the _ground_ render mode to render held items. Note that this does still use the ground display transform for the item model, so you can adjust the ground transformations to make models look like they're held better by these entities.

**Value:** 0, 1