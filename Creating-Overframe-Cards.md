**Currently Outdated** Will update when releasing my Editors.


So in the April 2026 update, Master Duel actually included two Overframe cards in the files but they are currently not used. They have 3191 (Black Luster Soldier - Soldier of Light and Darkness) and 3192 (Phantasmal Sacred Beasts of Chaos), but there's also support for 3190 (Black Chaos the Dark Chaos Magician) even though these regular cards are not in the game regularly. Since these cards are not available without modding further, we will focus on turning regular cards into Overframes for now. Using one of the files, you can turn any card into an overframe just putting the art into the game. It's possible to put them into the game otherwise for any card.

*Requirements*

-Note I will upload the default bundle so you only really need UABEA if using on the pixeltris mod of YGOMaster otherwise. 

You only need UABEA if you're using ygomaster only and using my uploaded default container to make it easier. 

1. Asset Studio you can find here (optional but preferred)-
https://github.com/aelurum/AssetStudio/releases/tag/v0.19.0

2. UABEA (needed for repacking asset container)-
https://github.com/nesrak1/UABEA

3. Eglen's great Floowandereeze And Modding tool if using for the regular game (untested for overframes but should work)
https://www.nexusmods.com/yugiohmasterduel/mods/372

---

You can use my default file here and skip to number 2 if you want, Asset Studio is only for finding the file in case the game updates the container in the future, but for now the same container should work right now regardless of language. I will update this in the future if the bundle changes. The default version is here-

https://drive.google.com/file/d/1kb9kKBqZsX7A-kR24Zxq7eK7NJwIWkwe/view?usp=drive_link

1. Our first step is finding the needed file in Asset Studio. If you're using my uploaded file, you don't need to do this. But in Asset Studio, just look for the asset bundle named SPCardSetting. This is the file we need for Overframes and it looks like this-


<img width="816" height="328" alt="Screenshot 2026-04-19 152321" src="https://github.com/user-attachments/assets/d5b296af-39ca-484a-bf88-d7233d7b154a" />

As you can see, this lists the actual cards we mentioned above. Now we need to edit it. You can right click and Export. 

---

2. Once we have our bundle, named b879c3a6, we need to open it in UABEA. 
It should look like this when selecting File then Load
<img width="495" height="227" alt="image" src="https://github.com/user-attachments/assets/185dda61-7036-4d8d-97f6-d297342a6c6a" />

If it asks about the bundle being compressed, choose Memory. 

<img width="477" height="221" alt="image" src="https://github.com/user-attachments/assets/87b3c3f7-ac0b-40f7-9d30-6480f6f2d528" />

Next we want to click on the Info button. That should bring up a new window that looks like this-


<img width="681" height="319" alt="Screenshot 2026-04-19 153255" src="https://github.com/user-attachments/assets/991b2562-31ef-48fd-a0ed-df27ce15e0d8" />

You need to highlight the actual SPCardSetting line in the window, then on the right select Export Dump. 

That will bring up a window to save a text file. Save it but don't change the name. Now in any text editor, you want to open it and look inside. It will look like this-

<img width="453" height="422" alt="image" src="https://github.com/user-attachments/assets/de909103-5286-43cd-a36f-c9a32c1b7c0b" />

Don't touch the upper part of the file, you only need to edit the numbers here. If the actual ID list looks like this-

```
1 Array Array (3 items)
   0 int size = 3
   [0]
    0 int data = 3190
   [1]
    0 int data = 3191
   [2]
    0 int data = 3192
```

Leave it like that at the start, but we are adding more entries, so you want to change the Array that says 3 items, and the int size that also says 3. These numbers MUST match the new entries or they will be ignored. You also need to number them properly. So to add a new Overframe, let's just add a new line for ID. You can find a full list of card ID's on my other page here-

https://github.com/MoonlitDeath/Master-Duel-Modding-Guide/wiki/Card-ID-List

For our test card, we are going to use ID 17433- Kurikara Divincarnate. So all we have to do here is add her ID to the mix so our file looks like this-

```
1 Array Array (4 items)
   0 int size = 4
   [0]
    0 int data = 3190
   [1]
    0 int data = 3191
   [2]
    0 int data = 3192
   [3]
    0 int data = 17433
```

Changes were, increased Array size from 3-4, int size from 3-4, copied new entry to be numbered properly at [3] and the new ID to match her ID. 

Now Save the file. Next, we go back into UABEA and on the same window we Exported, we want to Import Dump, making sure the SPCardSetting file is selected still. Select your SPCardsetting CAB text file. Then still in the Assets info window we just imported in, select File, then Save. It will probably say something about needing to save a second time so that's what we will do. Close that window, the Assets Info window and you will be back in the regular UABEA smaller window that we started with, click File and Save once more. This will update the new container. 

---

3. Putting the bundle back into the game-
Now that we have our edited bundle, you need to put it into the b8 folder. These folders all match the first two letters of the container, this time b8. Make sure it's your LocalData folder, NOT LocalSave. The location should be like-
C:\Program Files (x86)\Steam\steamapps\common\Yu-Gi-Oh!  Master Duel\LocalData\Your ID number folder\0000

If you already used my Requiem mod, you already know about replacing files here. 

---

4. Art-
Now we need an actual image for the card. In general, you want to use an art that has no text on it but has the full art and overframe. You can use the modding tool listed above if you want to overwrite MD's actual files, but for YGOMaster it's far easier, just put an image freely in the card file. The directory should be-

C:\Program Files (x86)\Steam\steamapps\common\Yu-Gi-Oh!  Master Duel\Requiem or YGOMaster\Data\ClientData\Card\Images\Illust\tcg

If you have no folders there in ClientData, you need to make them yourself, but my Requiem mod already has them of course. You need to number the image exactly as the card ID like this-

<img width="536" height="351" alt="image" src="https://github.com/user-attachments/assets/381ed418-7855-4966-a97a-b4d039dc152e" />

png or jpg is fine. The default Overframes have a size of 512x1024 but the game crops other sizes. You can experiment with different sizes if yours doesn't look right. Now we can test in game and our card looks like this-

<img width="730" height="332" alt="Screenshot 2026-04-19 160151" src="https://github.com/user-attachments/assets/bd661767-3a98-4df4-a1af-fb9d2ce30fa9" />
