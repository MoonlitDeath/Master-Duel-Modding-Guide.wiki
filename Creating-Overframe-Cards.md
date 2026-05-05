In the April 2026 update to Master Duel, the game included support for 3 Overframe cards, they have 3191 (Black Luster Soldier - Soldier of Light and Darkness) and 3192 (Phantasmal Sacred Beasts of Chaos), but there's also support for 3190 (Black Chaos the Dark Chaos Magician) even though these regular cards are not in the game regularly.


In the May 2026 update... they removed all that lol, but created an empty 'of' file called of_card_asset.bytes, this is currently what you would need to look for in Asset Studio. I will include it here though, but in case the game updates again and changes the containers, that's what you'd need to find. 


*Requirements*

-Note I will upload the default bundle so you only really need UABEA if using on the pixeltris mod of YGOMaster otherwise. 

You only need UABEA if you're using ygomaster only and using my uploaded default container to make it easier. 



1. UABEA (needed for repacking asset container)-
https://github.com/nesrak1/UABEA

2. Asset Studio you can find here (optional but preferred)-
https://github.com/aelurum/AssetStudio/releases/tag/v0.19.0

3. (Optional, for regular Master Duel to change images directly), Eglen's great Floowandereeze And Modding tool if using for the regular game (untested for overframes but should work)
https://www.nexusmods.com/yugiohmasterduel/mods/372

---

You can use my editor here, it handles the hex editing part for you. Inside you will find a small UI tool that lets you add cards by ID number which you can find on my other pages here on Github, and also includes a csv for both my Requiem mod and default Master Duel, just drag your Overframe Editor into whichever folder you are going to be working with. It also includes the Unity asset bundle that we need to edit, currently named a589d3b5. Future updates may change the container name. 

https://drive.google.com/file/d/1CPpoe9Vkzk9EVdUxrPrkXRaEyvvT2g2o/view?usp=drive_link

---


1. Once we open our editor, it would look like this for the Requiem mod after loading our csv file, it should auto detect the bytes file if in the same directory/folder as the Editor, otherwise just select Load-

<img width="479" height="256" alt="Screenshot 2026-05-05 111455" src="https://github.com/user-attachments/assets/a2fb4627-5829-40fa-95c8-c1f443789308" />



You can find the default game ID's here (keep in mind some cards below 4007 are not in the game normally, make sure you get a proper ID)
https://github.com/MoonlitDeath/Master-Duel-Modding-Guide/wiki/Card-ID-List

And my Requiem cards here-
https://github.com/MoonlitDeath/Master-Duel-Modding-Guide/wiki/Missing-Cards

Once we have a card ID, you only need to put it into the Card ID space in the editor and select Add and it adds it to the list. You can add cards freely here. Important- Once you are finished editing, make sure to hit the Sort button so they are in numerical order. Then select Save.







2. Once we have our bundle, named a589d3b5, we need to open it in UABEA. 
It should look like this when selecting File then Load
<img width="495" height="227" alt="image" src="https://github.com/user-attachments/assets/185dda61-7036-4d8d-97f6-d297342a6c6a" />

If it asks about the bundle being compressed, choose Memory. 

<img width="477" height="221" alt="image" src="https://github.com/user-attachments/assets/87b3c3f7-ac0b-40f7-9d30-6480f6f2d528" />

Next we want to click on the Info button. That should bring up a new window that looks like this-


<img width="681" height="329" alt="Screenshot 2026-05-05 112150" src="https://github.com/user-attachments/assets/7ec1003e-e550-4bf7-8db1-b4ea31f4e209" />


You need to highlight the actual of_card_asset.bytes line in the window, then on the right select Plugins on the right, then select Import txt, then Ok, it should bring up a window to select the of_card_asset.bytes file. Select it, then on the same window, select File, then Save. Then it should give you a message about needing to save twice, select ok, then close that window. In the smaller regular UABEA window we started with, select File and Save once more. That will update the a589d3b5 bundle. All you need to do now is move that into the game's folder inside the a5 folder in the C:\Program Files (x86)\Steam\steamapps\common\Yu-Gi-Oh!  Master Duel\LocalData\Your ID\0000

---

3. Art-
Now we need an actual image for the card. In general, you want to use an art that has no text on it but has the full art and overframe. You can use the modding tool listed above if you want to overwrite MD's actual files, but for YGOMaster it's far easier, just put an image freely in the card file. The directory should be-

C:\Program Files (x86)\Steam\steamapps\common\Yu-Gi-Oh!  Master Duel\Requiem or YGOMaster\Data\ClientData\Card\Images\Illust\tcg

If you have no folders there in ClientData, you need to make them yourself, but my Requiem mod already has them of course. You need to number the image exactly as the card ID like this-

<img width="536" height="351" alt="image" src="https://github.com/user-attachments/assets/381ed418-7855-4966-a97a-b4d039dc152e" />

png or jpg is fine. The default Overframes have a size of 512x1024 but the game crops other sizes. You can experiment with different sizes if yours doesn't look right. Now we can test in game and our card looks like this-

<img width="730" height="332" alt="Screenshot 2026-04-19 160151" src="https://github.com/user-attachments/assets/bd661767-3a98-4df4-a1af-fb9d2ce30fa9" />
