[![Mtgdb.Gui user interface](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/Ixalan_small.jpg?raw=true)](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/Ixalan_small.jpg?raw=true)

Mtgdb.Gui is a *Windows* application to search MTG cards, build decks and keep track of collection. It is **free** and **opensource**.

[Download link](http://goo.gl/LuC6ce)

[Forum thread](http://goo.gl/VXv71n) to get support or sumbit your feedback

Major features
--------------

- **Up-to date cards database** contains all MTG sets up to *Ixalan* and *Commander 2017*.
- **Import collection from _Magic The Gathering Online_.** You can also Load and save *decks* in MTGO-compatible format.
- **Drag-n-drop and copy-paste deck to _instantly import deck from websites_** and external applications.
- **Built-in update capabilites.** Updating images, data and the program itself can be done from whithin `Update` window
- **Card search by text** in [Lucene query language](https://lucene.apache.org/core/2_9_4/queryparsersyntax.html). Search string supports _syntax highlighting_ and _intellisense_. Intellisense uses _fuzzy text matching_. If you would type _nevin**i**ra_ and press `Ctrl`+`SPACE` the first suggested variant would be _Nevin**y**rral_.
[![search intellisense](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/search_intellisense.jpg?raw=true)](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/search_intellisense.jpg?raw=true)

- **Deck editor**. Supported deck formats are 
  * [Forge](http://www.slightlymagic.net/forum/viewforum.php?f=26)
  * [Magarena](http://www.slightlymagic.net/forum/viewforum.php?f=82)
  * [XMage](https://www.slightlymagic.net/forum/viewforum.php?f=70)
  * [Magic The Gathering Online](https://github.com/NikolayXHD/Mtgdb/wiki/2.2-Import-collection-&-decks-from-Magic-The-Gathering-Online).
  * [Cockatrice](https://cockatrice.github.io/) supports the deck format used by Magarena. 
  * To enable compatibility with [Riiak's DotP 2014 Deck Builder v1.5.0.3](https://www.slightlymagic.net/forum/viewtopic.php?f=99&t=10999) I posted a patched version of it [here](https://www.slightlymagic.net/forum/viewtopic.php?f=99&t=10999&start=270#p213467). The patched version supports Forge deck format.
- **Collection editor** to track which cards you own.
- One-click **filter buttons** let you instantly filter cards by common properties such as abilities `Flying`, `Haste`, type, manacost and so on.
[![filter buttons](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/filter_buttons.jpg?raw=true)](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/filter_buttons.jpg?raw=true)

- **Filter by Legality** 
- Possibility to either **show or hide card duplicates** in search result. Namesakes can be confusing when creating a deck or building some statistics. But sometimes you want to put into your deck a specific version of a beautiful island. Check `Show duplicates` button to show all variants of a card.
[![show duplicates](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/show_duplicate.jpg?raw=true)](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/show_duplicate.jpg?raw=true)

- **Inplace sort buttons**
[![sort](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/sort.jpg?raw=true)](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/sort.jpg?raw=true)

- **Statistics charts.** Deck mana curve, deck / collection price breakdown, custom reports supported.
[![mana curve](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/statisitcs_manacurve.jpg?raw=true)](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/statisitcs_manacurve.jpg?raw=true)

Minor features
--------------

- **Zoom in** card image by left-clicking it. Zoom out by left-clicking zoomed image.
- **Showing _card back_ for _flipped_ cards or _meld pair_ / _melded_ card for meld cards.** Can be done by mouse scroll on zoomed card image.
- **Undo/redo** changes in deck, filters and so on. Works even after closing the program and starting it again.
- **Card text translations to all languages supported by Gatherer** (including russian, spanish, portugal and etc.)

[Temporarily unavailable, only card names are translated. Working on fix.]

- **Printing proxies** is supported by exporting deck to images printable on A4 paper
[![proxy](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/proxy.jpg?raw=true)](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/proxy.jpg?raw=true)
- **Tooltips** on most user interface elements.
- **This help** can also be considered an important feature
- **Search result highlighting**
[![Filter buttons example](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/Filter_example.jpg?raw=true)](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/Filter_example.jpg?raw=true)
- **Using images from Mtgdb.Gui in Forge.** You can export images downloaded for Mtgdb.Gui to Forge directory using Mtgdb.Integration.Forge.exe. With High Quality images enything gets prettier :). See [details](https://github.com/NikolayXHD/Mtgdb/wiki/9.1-How-to-use-images-from-Mtgdb.Gui-in-Forge)
- **Using card images you already have with Mtgdb.Gui**, see [details](https://github.com/NikolayXHD/Mtgdb/wiki/9.2-Using-custom-images-in-Mtgdb.Gui).
- **Allways showing the last card added/removed to deck in search result.** Even if it doesn't matches filter. The people who used Magic Duel's online deck builder will understand me. It is such an annoying thing when you have a filter, then you remove a card, and you cannot quickly undo as the card disappears from search result. This is not going to happen in Mtgdb.Gui!
