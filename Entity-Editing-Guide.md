## Old-School entities: 
_/newent type_idx attr1 attr2 attr3 attr4 attr5
This became, quite annoying since it limits us to a certain set of attributes and remembering all of them? Or having to make a mapname.cfg to just load in your mapmodels or textures for the proper index? I don't think so...

## New-School entities:
Although the new-school entities still store the old attribute values, those are mainly there to keep the engine at bay. (Unless it has a reason to be fixed, it'll just be stored along. Since it tends to store yaw etc.)

/newgent classname key value key value key value key value key value
It is limited to 5 key values for initializing. If in the near future this has to be extended, so it can be done.

The current set of classes to spawn are:
                  key   value
* **playerstart** 
* **door**       model filename

## How to use the new-school key properties?
There are a few several commands:
* ent_set_attr keyname value
* ent_get_attr keyname
* ent_list_attr
