Creating a new entity is a pretty simple process.

# Requirements.

Cotton should be up and running.

# Let's start!

1. Open LDtk and open the `Entities` Tab.
<p align="center">
    <img
    src="https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/1.png" />
</p>

2. Click the `+` button to create a new entity.

<p align="center">
    <img
    src="https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/2.png" />
</p>

3. Give the entity a name and close it.
![LDtk layer](https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/3.png)
4. Open your `Cotton` in your favorite code editor and go to `Source/scripts/entities`. Create a new file there.
![LDtk layer](https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/4.png)
5. Make sure to **name it the same** as your `entity` in LDtk, just for consistency.
![LDtk layer](https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/5.png)
6. Add `EntityTemplate` as parent for the Entity so it will act like an entity.
![LDtk layer](https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/6.png)
7. Open the entityDictionary (`Source/scripts/entities/index.lua`).
![LDtk layer](https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/7.png)
8. Import your newly created entity file and add it to the dictionary.
![LDtk layer](https://raw.githubusercontent.com/unbelievableflavour/cotton/master/Docs/images/newEntities/8.png)
