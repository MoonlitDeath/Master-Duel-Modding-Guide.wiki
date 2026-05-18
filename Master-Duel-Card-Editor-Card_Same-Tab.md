<img width="744" height="493" alt="Screenshot 2026-05-18 180849" src="https://github.com/user-attachments/assets/b1af87cb-e3f3-49a1-8ac7-3ffa89740944" />


The first tab we have is the Card_Same tab. You need to have the CARD_Same.bytes.dec in the same folder or load it. When finding the bytes file in Asset Studio, you may actually have 2 card_same files, you want the one that is the larger file size. You can use the Inject Update button to combine them though. 

Card_Same is the file that determines how a card acts towards as another, such as being an alternate art, having effects that treat the left card as the right card (such as Harpy Lady) and also allows to take the card's effect for custom cards.

For the tabs-

Open Dec- Opens the card_same file

Save- Save with the same name as was opened, card_same.bytes.dec

Save As- Save with a custom name if you're using multiple files, just make sure to rename it before packing in UABEA

Add Row Above- Make sure you highlight an entry and place a row above.

Delete Row- Delete the selected Row/Rows

Load csv- This is for names only to display the ID and card name to help.

Sort by ID- This is important, the order must be in order as with all files, make sure to click this always before saving

Inject Update- Load another card_same file (usually an update) to inject into the loaded file, will give a prompt and text message you can check before clicking OK.



As for the layout of what everything means-

The first ID MUST be the secondary card, then the card on the right is the base that it points to. 

Values go like-

0 Card acts as the second card, like Harpy Lady, can not have more than 3x of the card.
1+ Card acts as the second card and is an alternate art. This value must not be the same for any card pointing to the original card. Doesn't allow more than 3x of the card.
256- regular modifier to show the card acts as the second card somewhere, whether in hand or graveyard, these cards act as the second card only in certain situations and can have 3x along with 3x of the second card.

Important, if you want a custom card to copy the effect of a base default card, this is where to set it as an alternate art. The secondary card will copy the effect of the original card ID, thus creating custom cards, however, during duels, it takes the name and description of the base card, so be aware of that.