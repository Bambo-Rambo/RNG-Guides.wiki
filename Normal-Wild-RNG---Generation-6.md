
**What you will need:**

**Tools**

* [3DS RNG Tool](https://github.com/wwwwwwzx/3DSRNGTool/releases/tag/1.0.5)

* [Pcalc for 3DS](https://gbatemp.net/threads/pokecalcntr-for-gen-6-the-rng-tool-suite-for-the-3ds.473221/) or [CitraRNG for Citra Emulator](https://github.com/Admiral-Fish/CitraRNG/releases/tag/v3.1.0)

# **In game**

* Repels and Max Repels (Recommended to have both)

* Shiny Charm (Recommended if going for shinies)

* Synchronize in the first slot if you want a specific nature or Illuminate if you don’t care about nature

* It is highly recommended to be very familiar with Friend Safari RNG

*  Memories do **NOT** affect Normal Wild RNG so no need to worry about them

As you already know, in generation 6, honey and sweet scent are useless in about 90% of the places because they trigger hordes. So unless you want/can use Poke Radar or Dexanv, the only way to activate an encounter for a single Pokemon, is to take a step/turn at the right time. This is especially useful in OR/AS on 3DS since Dexnav has unstable delays that cannot be predicted 100% yet.

In this guide we are going to see how to trigger an encounter with a single step/turn at the desired frame. Also since Normal Wild's behavior can vary depending on the location, we are gonna try to cover all possible variants and suggest some useful tips for each case.

# **Getting Started**

First choose ‘’Normal Wild‘’ category in the 3DS RNG Tool and use the reseed method to find a frame that satisfies your requirements about IVs and shinyness, the rest (species, nature etc) will be manipulated later. When you find it, right click on it and **Set it as Target Frame**. If you aim for a shiny and have the shiny charm, you have 3 possible identical frames to aim for so the even/odd frame issue won't cause any trouble. I am gonna RNG a super size Pumpkaboo [(slot 12)](https://sites.google.com/site/pokemonslots/gen-vi/x) at Route 16 and I had already saved in the appropriate spot. 

![](https://i.imgur.com/eGELNUh.png)

If you are planning on synchronizing the nature (we do this later), check the ‘’Assume Synced‘’ button to see if syncing will affect the gender. Ιn my case it actually does so my final target will look like this:

![](https://i.imgur.com/WMv2AEH.png)

# **Setting up the tool**

Open the Tiny Timeline Tool and set the Rate to 13 if you are in grass and to 7 everywhere else (caves, route 9, route 17 etc). If your lead's ability is Illuminate, the Rate is 26 for grass and 14 for caves. I am using a synchronizer and my area is grassy so 13 is the number I should set the Rate to.


**Very Important: The following steps will only work if you are trying normal wild RNG in the following places:**

**X/Y: Half of the grassy areas including Route 16, Friend Safari, Route 17 (snow).**

For caves and the rest of the Routes, there is a minor difference to the setup that we 're gonna see later in the guide.

**OR/AS: Everywhere**

Check the ‘’Consider delay’’ button and click ‘’Calibrate’’. If the tool is connected to your console, the NTR Helper will calibrate the TinyMT for you, otherwise you ‘re gonna have to do it manually every time (not recommended).

This is how your screen should look like:

![](https://i.imgur.com/FArEDrl.png)

According to the tool, with my current setup at frame '435510', I will get **no** encounter but even if I did, I would get a lvl 36 Foongus and the nature wouldn't sync. Definitely not what I was looking for so I need to find a yellow TinyMT index, which gives me slot 12 and syncs the nature. After scrolling up a bit, I found the following TinyMT index: 

![](https://i.imgur.com/z1AzLV7.png)

Enct? is 4 (<13 which is the encounter rate so it becomes yellow and will actually trigger the encounter), Sync? is 'O' which means nature will sync and slot is 12 which is the super size Pumpkaboo I aim for. That's the perfect index for me but it appears between frames '323550' and '323710' which is way before my target (435510) so now I need to match my main Target Frame with this index.

# **Manipulating the TinyMT**

If you already know how to do this, you can skip to [‘’Advancing to the target frame, hitting our target Pokemon‘’](https://github.com/Bambo-Rambo/RNG-Guides/wiki/Normal-Wild-RNG---Generation-6#advancing-to-the-target-frame-hitting-our-target-pokemon)

(Before doing anything, make sure you have got rid of the cooldown that exists after each battle. Take a few steps, 5 for grass and more for caves. In any case I use a whole repel to be sure).

Since my desired index appears before my target, I need to stop the TinyMT from advancing, while the main frame still advances so it can catch up. Entering the bag, advances the TinyMT by 1 index and then freezes it, but exiting the bag also advances it again by a specific (although not fixed) number which is affected depending on your location. At route 16, I found out that it advances by 27 indexes approximately. 27 indexes means around **~1898 main frames**. We are taking notes of these so we can find out how many frames we need to stay inside the bag. 

At this point we can calculate this number. My target frame is '435510' and the desired index appears between '323550' and '323710' so I am gonna subtract ~323570 (random choice which belongs to the range mentioned above) from 435510 and then add ~1898 which will result in 113838. That's the number of frames I will stay inside the bag. (If you are on Citra, make a save state inside the bag around 2000 frames before exiting).

So after staying inside the bag for that long, I exit and then click ‘’Calibrate’’ again and that's the results I get:

![](https://i.imgur.com/SQNBro8.png)

Pretty close to my target index so that was a decent try. Let's try again. According to the tool, if I had stayed inside the bag for around ~550 frames more, I would land to my target index. (On Citra you can reload the save state you made for this very purpose). 1898 + 550 = 2448 so I am gonna enter the bag again and exit after 2448 frames. Let's give it a try.

![](https://i.imgur.com/X0Rws0t.png)

Success! Frame 435510 matches to the desired index so we are done with the TinyMT part and all we need to do is advance to our frame.

# **Advancing to the target frame, hitting our target Pokemon**

The difficult part is done but we still need to mind a few things:

* In most places on X/Y, after exiting the bag, if you close the X menu, you will get a single TinyMT advancement which destroys your TinyMT setup and thus makes you miss your index. Closing the menu this way, lets you avoid this since it doesn't have enough time to occur, but in places like Route 9 and Route 7 the delay is higher and this is an issue. In this case, each time you exit the bag, quickly close the X menu once in order to 'waste' this advancement.

* The NPC influence in gen 6 is huge and advances the TinyMT, so you need to reduce it as much as possible and pretty much force it to become consistent.

Here is my method on how to avoid these issues and hit the correct frame/index no matter what:

When you get close, press **start** and **select** to freeze the game and keep tapping **select** until you are 10 frames before your target, mine is 435510 so I freeze at 435500 **(the X menu is still open)**. Hold the **X** button and tap **select** 8 times to advance 8 frames while slowly closing the menu. The purpose here, is to immediately rotate your character when you get control of it.  Your screen should look like this in that order:

![](https://i.imgur.com/U73dy5O.png)
![](https://i.imgur.com/XfDmJrm.png)
![](https://i.imgur.com/6j4XtG0.png)
![](https://i.imgur.com/dyMtcmi.png)
![](https://i.imgur.com/hgnJVxx.png)


At this point, simply hold **D-pad** in a different direction than the one your character is looking and tap **A** to make a turn. If everything's done right, you will trigger the encounter at the right frame.

![](https://i.imgur.com/pUbLWRe.png)
![](https://i.imgur.com/An78lh9.png)

# Different cases

As said above, this setup is wrong for places like caves (X/Y only) and some routes (especially the noisy ones - X/Y only).

For these locations, you actually hit the next TinyMT index than the one you make a turn in. To see every available TinyMT index, **the ‘’Consider delay’’ button must be UNCHECKED.** So in the following example, making a turn at index 38 (397101-397315) will give me the specs of index 39, so the encounter will be successful and I will get a slot 11 Pokemon with the nature synced:

![](https://i.imgur.com/qWNzHLJ.png)

![](https://i.imgur.com/PGKnjqD.png)


