Creating a new entity is a pretty simple process.

# Requirements.

Cotton should be up and running.

# Let's start!

1. Open LDtk and open the `Entities` Tab.
<p align="left">
    <img
    src="https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/1.png" />
</p>
<br />

2. Click the `+` button to create a new entity.

<p align="left">
    <img
    src="https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/2.png" />
</p>
<br />

3. Give the entity a name and close it.

<p align="left">
    <img
    src="https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/3.png" />
</p>
<br />

4. Open your `Cotton` in your favorite code editor and go to `Source/scripts/entities`. Create a new file there.

<p align="left">
    <img
    src="https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/4.png" />
</p>
<br />

5. Make sure to **name it the same** as your `entity` in LDtk, just for consistency.

<p align="left">
    <img
    src="https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/5.png" />
</p>
<br />

6. Add `EntityTemplate` as parent for the Entity so it will act like an entity.
Example script:
```lua
class("YourNewEntityNameHere", {}).extends(EntityTemplate)
```

<p align="left">
    <img
    src="https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/6.png" />
</p>
<br />

7. Open the entityDictionary (`Source/scripts/entities/index.lua`).

<p align="left">
    <img
    src="https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/7.png" />
</p>
<br />

8. Import your newly created entity file and add it to the dictionary.

<p align="left">
    <img
    src="https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/8.png" />
</p>
<br />

9. That's it! You've now created a fully useable entity!