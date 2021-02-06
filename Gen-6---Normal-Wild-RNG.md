
**What you will need:**

**Tools**

•	[3DS RNG Tool](https://github.com/wwwwwwzx/3DSRNGTool/releases/tag/1.0.5)

•	[Pcalc for 3DS](https://gbatemp.net/threads/pokecalcntr-for-gen-6-the-rng-tool-suite-for-the-3ds.473221/) or [CitraRNG for Citra Emulator](https://github.com/Admiral-Fish/CitraRNG/releases/tag/v3.1.0)

**In game**

•	Repels and Max Repels (Recommended to have both)

•	Shiny Charm (Recommended if going for shinies)

•	Synchronize in the first slot if you want a specific nature or Illuminate if you don’t care about nature

•	It is highly recommended to be very familiar with Friend Safari RNG

Normal wild's RNG behavior can vary depending on the location but we are gonna try to cover all possible variants and suggest some useful tips for each case.

First you need to find a frame that satisfies your requirements using the reseed method. When you find one, right click on it and **Set as Target Frame**. I am gonna RNG a super size Pumpkaboo (slot 12) at Route 16 and I had already saved in the appropriate spot. 

Open the Tiny Timeline Tool and set the Rate to 13 if you are in grass and to 7 everywhere else (caves, route 9, route 17 etc). If your lead's ability is Illuminate, the Rate is 26 for grass and 14 for caves. I am using a synchronizer and my area is grassy so 13 is the number I should set the Rate to.

**Setting up the tool**

Check the ‘’Consider delay’’ button and click ‘’Calibrate’’. If the tool is connected to your console, the NTR Helper will calibrate the TinyMT for you, otherwise you ‘re gonna have to do it manually every time (not recommended).

This is how your screen should look like:

![](https://i.imgur.com/FArEDrl.png)

According to the tool, with my current setup at frame '435510', I will get **no** encounter but even if I did, I would get a lvl 36 Foongus and the nature wouldn't sync. Definitely not what I was looking for so I need to find a yellow TinyMT index, which gives me slot 12 and syncs the nature. After scrolling up a bit, I found the following TinyMT index: 

![](https://i.imgur.com/z1AzLV7.png)

Enct? is 4 (<13 which is the encounter rate so it becomes yellow and will actually trigger the encounter), Sync? is 'O' which means nature will sync and slot is 12 which is the super size Pumpkaboo I aim for. That's the perfect index for me but it appears between frames '323550' and '323710' which is way before my target (435510) so now I need to match my main Target Frame with this index.

**Manipulating the TinyMT**

(Before doing anything, make sure you have got rid of the cooldown that exists after each battle. Take a few steps, 5 for grass and more for caves. In any case I use a whole repel to be sure).

Since my desired index appears before my target, I need to stop the TinyMT from advancing, while the main frame still advances so it can catch up. Entering the bag, advances the TinyMT by 1 index and then freezes it, but exiting the bag also advances it again by a specific (although not fixed) number which is affected depending on your location. At route 16, I found out that it advances by 27 indexes approximately. 27 indexes means around **~1898 main frames**. We are taking notes of these so we can find out how many frames we need to stay inside the bag. 

At this point we can calculate this number. My target frame is '435510' and the desired index appears between '323550' and '323710' so I am gonna subtract ~323570 (random choice which belongs to the range mentioned above) from 435510 and then add ~1898 which will result in 113838. That's the number of frames I will stay inside the bag. (If you are on Citra, make a save state inside the bag around 2000 frames before exiting).

So after staying inside the bag for that long, I exit and then click ‘’Calibrate’’ again and that's the results I get:

![](https://i.imgur.com/SQNBro8.png)

Pretty close to my target index so that was a decent try. Let's try again. According to the tool, if I had stayed inside the bag for around ~550 frames more, I would land to my target index. (On Citra you can reload the save state you made for this very purpose). 1898 + 550 = 2448 so I am gonna enter the bag again and exit after 2448 frames. Let's give it a try.

![](https://i.imgur.com/X0Rws0t.png)

Success! Frame 435510 matches to the desired index so we are done with the TinyMT part and all we need to do it reach our frame.

**Hitting the target frame**

The difficult part is done but we still need to mind a few things:

* In most places on X/Y, after exiting the bag, if you close the X menu, you will get a single TinyMT advancement which destroys your TinyMT setup and thus makes you miss your index. Closing the menu this way, lets you avoid this since it doesn't have enough time to occur, but in places like Route 9 and Route 7 the delay is higher and this is an issue. In this case, each time you exit the bag, quickly close the X menu once in order to 'waste' this advancement.

* The NPC influence in gen 6 is huge and advances the TinyMT, so you need to reduce it as much as possible and pretty much force it to become consistent.

Here is my method on how to avoid these issues and hit the correct frame/index no matter what:

When you get close, freeze the game and keep tapping **select** until you are 10 frames before your target (the X menu is still open). Hold the **X** button and tap **select** 8 times to advance 8 frames. Your screen should look like this in that order:

![](https://i.imgur.com/MJcNDi8.png)
![](https://i.imgur.com/dfpMSgD.png)
![](https://i.imgur.com/mtWcJoa.png)
![](https://i.imgur.com/lBreHH2.png) 
![](https://i.imgur.com/ZIXbrIv.png)


At this point, simply hold **D-pad** in a different direction than the one your character is looking and tap **A** to make a turn. If everything's done right, you will trigger the encounter at the right frame.

![](https://i.imgur.com/pUbLWRe.png)
![](https://i.imgur.com/An78lh9.png)

More notes to be added soon.
