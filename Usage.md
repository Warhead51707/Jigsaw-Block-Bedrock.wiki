# ⚠️❗Early Access Information
This is **not** the full extent of documentation we plan to offer in the wiki. Due to time constraints, the following documentation highlights only the changes we made in the Bedrock version of the system. The specifics behind jigsaw functionality and configuring the block itself can be found via online resources on the Java system or by reading the official [wiki page](https://minecraft.wiki/w/Jigsaw_Block).

# 🧩 Obtaining the Block
To obtain the JBB jigsaw block, enter the following command as an operator: `/give @s jigsaw:jigsaw_block`

![command](https://i.imgur.com/xjkCrfd.png) 

# ✨ Using the Block

![interface](https://i.imgur.com/ft8Lek3.png)

As of right now, we do not have a full tutorial on how to use the jigsaw block. **We do plan to write a complete tutorial in the near future**. 

Luckily, the Bedrock system is accurate enough for Java tutorials on jigsaw block logic to cross over. If you need any help with configuring jigsaws or jigsaw placement, please refer to our resources on the homepage. 

Depending on how your installation is configured, you can access our example structures and example template pools as a reference for your jigsaw structure. You can find the build worlds for these example structures in the `structures/jigsaw/tests/` directory.

# 🎲 Creating a Template Pool
If you are not familiar with template pools, please read the official wiki page [here](https://minecraft.wiki/w/Template_pool).

The first step of creating your template pool is to name it. The name of your template pool will correspond to the file path to your template pool's `.json` file. 

![targetpool](https://i.imgur.com/Vnu2AxP.png)

I've chosen to name mine `den:start`.

![denstart](https://i.imgur.com/yPnktL2.png)

After you have configured your jigsaw appropriately, it's time to create your template pool file! As written previously, the name corresponds to the file path as follows.

My template pool name is `den:start`, note the file I created that corresponds to my name `scripts\JigsawBlockBedrock\datapack\template_pool\start.js`.

![myfilepath](https://i.imgur.com/cvijnkT.png)

Voila! You can now create the data for your template pool. In your template pool file, please make sure your pool is exported as follows:

```js
const templatePool = {
    fallback: "minecraft:empty",
    elements: [
        //Element data here
    ]
}

export default templatePool
```

# ❗ Template Pool Restrictions
We are working hard to close the gap in the limitations between the Bedrock version and the Java version. Unfortunately, we do not offer terrain matching, processor lists, or feature element types.

```js
const templatePool = {
    fallback: "minecraft:empty",
    elements: [
        {
            weight: 1,
            element: {
                element_type: "minecraft:single_pool_element", // feature element types invalid
                projection: "rigid", // cannot be set to terrain_matching
                location: "jigsaw:tests/den/burrow/burrow_start",
                processors: "minecraft:empty" // must remain empty
            }
        }
    ]
}

export default templatePool
```
