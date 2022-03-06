# How we did it?

Hello there people. Here there is a quick tutorial about how to rip the damn sprites.
As a wise man said once: “Okaaay let’s gooo”

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image10.png)

**You will need a lot of:**

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/patience.jpg)

1. We need to install all the necessary things. Download Winkawaks Neo Geo Emulator and the Windjammers Rom. (Google it, it’s easy to find)

2. Go to [this website](https://spritedatabase.net/download) and download AnimGet

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image8.png)

3. Go to [this website](https://www.codeandweb.com/texturepacker) and download TexturePacker.

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image1.png)

**IMPORTANT! Delete the WinKawaks zip file after extracting the files.**

**Step 1.**

Open WinKawaks.

File → Load Game → Windjammers → OK

Once the game is loaded, be sure to have the following settings on the emulator:

Video → Set background color → Green

Correct window ratio →  None

Select video blitter →  Normal

Game →  neogeo settings →  Console

Now start a game and choose the desired character, stage etc. We recommend to configure properly the controls to play more comfortably.

Game → Redifine keys… → Player 1

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image12.png)

The main keys that will be user will be A and S. The other configuration below can be keeped as it is, no changes needed. In this case, F1 is the Player 1 Start button.

To play more comfortably we choose PVP to avoid the rival upsetting us.

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image14.png)

Once the character and stage are selected, wait until the game starts. As soon as it begins, go to File → Save State, to have a save state and come back at the beginning of the game.
You can stop the emulation with Enter. To load the save state, go to File → Load state.

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image4.png)

With the game pause, go to Tools → Shot Factory (ctrl + f) and this window will pop-up.

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image7.png)

All checkbuttons are the sprites that can be seen at this moment on the screen. You must disable the ones that are not wanted. Also you must disable 8x8 Layer in case you want to remove the UI layer.

Here the tutorial is splitted in two different parts:

* Automatic Way (quick but not very precise and messy)
* Manual Way (slow but precise and ordered)

Choose wisely depending on the time and patience you have available.

## Automatic Way

After disabling 8x8 if you wanted, go stepping frames and disable the not desired sprites.

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image9.png)

Once finished, open AnimGet.

Go to Observe → Start. This will begin taking screenshots every time it detects on screen any change every 10 milliseconds. The last 2 screenshots taken will be compared and, if there’s no difference, one won’t be saved.

Once started the “Observe”, come back to the emulator and press enter to start the game.
While playing, AnimGet will be saving automatically every image seen on the screen.

**!!! It can only take around 1054 elements so be aware of not overpassing the limit, otherwise the program will stop working. (See down left on the app)**

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image5.png)

Once finished, go to ScreenShots → Save. Automatically, in the same location where the program is located, a folder will be created with all the photos taken.

We recommend to isolate in another folder all the images that interest you.

## Manual Way

Make a list with all the movements and sprites to take and clear them off as soon as you already have the corresponding screenshots.

Manually take screenshots frame by frame with the help of Shot Factory. Within the game, pressing SHIFT + SPACE advances the game 1 frame and you can control the character at ease slowly.

With each movement captured, save it in a folder with the corresponding name and follow the next steps of the tutorial. This way it is more organized.

**Step 2**

Open Photoshop with a single screenshot. Photoshop will take the size of it and make a new PSD file.
* Create a new layer
* Remove the first layer previously created.
* Drag and drop the image to Photoshop and press enter.

_As we previously mentioned, what it is recommended to do is to follow this step by groups. What we mean is that you should create various photoshop files, one for each animation._

Repeat with all images and later there will be a lot of layers (in case you have done the automatic way). Select them all and Right Click → Rasterize Layers.

To remove the green background, go to Selection → Color Range. Put the tolerance at the maximum (200?) and take the green color with the color pipe.

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image11.png)

Once you click OK, only this green color will be selected. Everything will be removed when click Delete.

To make this process quickier do the following:
* Make visible the layer you want to edit.
* Selection → Color Range; Enter; Delete; Click with the square selection tool outside the image.
* Make this layer invisible and go on to the next layer.

Once you have all the sprites, make them all visible and go to File → Export → Layers to file.

Depending on the Photoshop Version it might be File → Command Sequences or something similar → Layer Comps to Files

Select PNG-24 file type, select include ICC Profile, transparency and Cut Layers (see the image below).

Be aware of the path of the file and the prefix name. The prefix write the name of the corresponding animation or sprite to follow an order.

Then execute and wait. It might look buggy, but photoshop is working so do not touch it for a while.

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image13.png)

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image16.png)

**Step 3**

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image3.png)

**The worst has ended, you’ve almost done it!**

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image6.png)

Having the folder with the beautiful sprites exported from Shotofop (Photoshop for friends), open the TexturePackerGUI program. If this is the first time it has been opened, click on “No i just want to create sprite Sheets”. Then drag all the sprites at once into the left part of the program.

At the bottom right, go to Advanced Settings.
Configure as shown in the image to the right.
As you change things, you will see that the spritesheet changes by itself. ALERT! In “Sort By”, put By Name so that everything is well ordered.

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image15.png)

Once finished, click this button. WARNING, pressing it releases an immeasurable amount of dopamine.

![](https://github.com/PauM4/Windjammers/blob/main/Wiki%20assets/Art/How%20we%20did%20it/image2.png)

Repeat the process with all sprites. And remember, **journey before destiny.**