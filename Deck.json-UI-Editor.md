Updated page on my Patreon page, my modding stuff is always free, its just easier to organize things on there-
https://www.patreon.com/MoonlitDeath/posts/master-duel-item-160933033


This is a deck UI editor for creating quick .json files from a list of cards. 

Deck UI Editor download- https://drive.google.com/file/d/1_ddmRJoGDoIjWzs55bgMj9V0AO2SJ9TJ/view?usp=drive_link

Version 2, has some format options for mass editing lists for the cardlist and cardcraftable json if you're editing- https://drive.google.com/file/d/1sD0Z6EeA1es9UxIeX8vHRP1xeG88pzFj/view?usp=drive_link

You need a csv/spreadsheet or text of card names to load to find the ID's, you can find the last update here-

https://drive.google.com/file/d/1PlDE_ye-qF1226ziFpW-u1B136ODec3x/view?usp=drive_link


If you're already using my Requiem mod, you can use this list. It obviously might not work or lead to wrong card ID's if you do not have my mod, double check ID's in game.

https://drive.google.com/file/d/1aYDA38xxqpja6CS9_Ijf6VoVotIvddx4/view?usp=drive_link

Basically you can take and copy text like this from Yugipedia to create a deck, copy the card names. The UI should be able to ignore Monster, Spell, Trap. 
<img width="784" height="484" alt="Screenshot 2026-04-04 130907" src="https://github.com/user-attachments/assets/7353a2e3-4edb-4b25-839e-5580b193dc62" />


Inside the UI, load the csv file so it can read the names, paste the names on the left window-

<img width="784" height="694" alt="Screenshot 2026-04-04 131233" src="https://github.com/user-attachments/assets/cf034973-c0eb-42e7-9dcb-8475df19914e" />

click Build ID List, then Copy ID. On the top tabs, click the json tab and paste your ID's into the upper right box. On the left side, you can select the various accessories from the list, you must have the ItemID.json from ygomaster in the same folder as the UI exe so it can read it. On the three main cards, it does bring down a list of ALL cards, but you should find the ID's in the first tab and manually type them into the box. Afterwards, just name the deck, save it, then you can load it in the game's deck edit by selecting the upper right corner button in Deck Edit, Load File. When setting up duels in the main menu Duel button, you can load the file here too. ALWAYS do extra deck cards split, do them like you would the regular deck in the first tab, then again pasting in the 2nd window in the json tab for the extra deck, double check how it looks in the Preview.json section. 

Note, it should skip if you copy sections like Monster Cards, Spell Cards or actual text like that, that's normal and should only give you card ID's. 

