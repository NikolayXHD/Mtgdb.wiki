Mtgdb.Gui is a *Windows* application to search MTG cards, build decks and keep track of collection. It is **free** and **opensource**.

[Download link](http://goo.gl/LuC6ce)

[Forum thread](http://goo.gl/VXv71n) to get support or sumbit your feedback

Major features
--------------

#### *Up-to date cards database* contains all MTG sets up to *Ixalan* and *Commander 2017*
[![Mtgdb.Gui user interface](../blob/master/output/help/img/Ixalan_small.jpg?raw=true)](../blob/master/output/help/img/Ixalan_small.jpg?raw=true)

#### Import collection from *Magic The Gathering Online*
You can also Load and save *decks* in MTGO-compatible format. See [details](2.2-Import-collection-&-decks-from-Magic-The-Gathering-Online).

#### Drag-n-drop and copy-paste deck to _instantly import deck from websites_
and external applications. See [details](2.1-Drag-n-drop-and-paste-from-Clipboard-to-import-decks-from-websites).

#### Built-in update capabilites
Updating images, data and the program itself can be done from whithin `Update` window
[![update](../raw/master/output/help/img/update_window.jpg)](../raw/master/output/help/img/update_window.jpg)

**Card search by text** in [Lucene query language](https://lucene.apache.org/core/2_9_4/queryparsersyntax.html). See [details](4.1-Search-syntax). Search string supports _syntax highlighting_ and _intellisense_. Intellisense uses _fuzzy text matching_. If you would type _nevin**i**ra_ and press `Ctrl`+`SPACE` the first suggested variant would be _Nevin**y**rral_.

[![search intellisense](../blob/master/output/help/img/search_intellisense.jpg?raw=true)](../blob/master/output/help/img/search_intellisense.jpg?raw=true)

**Deck editor**. See [details](2.-Deck-and-Collection-Editor). Supported deck formats are 
* [Forge](http://www.slightlymagic.net/forum/viewforum.php?f=26)
* [Magarena](http://www.slightlymagic.net/forum/viewforum.php?f=82)
* [XMage](https://www.slightlymagic.net/forum/viewforum.php?f=70)
* [Magic The Gathering Online](../wiki/2.2-Import-collection-&-decks-from-Magic-The-Gathering-Online).
* [Cockatrice](https://cockatrice.github.io/) supports the deck format used by Magarena. 
* To enable compatibility with [Riiak's DotP 2014 Deck Builder v1.5.0.3](https://www.slightlymagic.net/forum/viewtopic.php?f=99&t=10999) I posted a patched version of it [here](https://www.slightlymagic.net/forum/viewtopic.php?f=99&t=10999&start=270#p213467). The patched version supports Forge deck format.

**Collection editor** to track which cards you own.

One-click **filter buttons** let you instantly filter cards by common properties such as abilities `Flying`, `Haste`, type, manacost and so on. See [details](3.-Filter-buttons).

[![filter buttons](../blob/master/output/help/img/filter_buttons.jpg?raw=true)](../blob/master/output/help/img/filter_buttons.jpg?raw=true)

**Filter by Legality** 

[![filter by legality](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/filter_legality.jpg?raw=true)](https://github.com/NikolayXHD/Mtgdb/blob/master/output/help/img/filter_legality.jpg?raw=true)

Possibility to either **show or hide card duplicates** in search result. Namesakes can be confusing when creating a deck or building some statistics. But sometimes you want to put into your deck a specific version of a beautiful island. Check `Show duplicates` button to show all variants of a card.

[![show duplicates](../blob/master/output/help/img/show_duplicate.jpg?raw=true)](../blob/master/output/help/img/show_duplicate.jpg?raw=true)

**Inplace sort buttons.** See [details](5.-Sort). 

[![sort](../blob/master/output/help/img/sort.jpg?raw=true)](../blob/master/output/help/img/sort.jpg?raw=true)

**Statistics charts.**

| mana curve | deck price | custom chart |
|------------|------------|--------------|
|[![mana curve](../blob/master/output/help/img/statisitcs_manacurve.jpg?raw=true)](../blob/master/output/help/img/statisitcs_manacurve.jpg?raw=true) | [![deck price](../blob/master/output/help/img/statistics_deck_price.jpg?raw=true)](../blob/master/output/help/img/statistics_deck_price.jpg?raw=true) | [![custom report](../blob/master/output/help/img/statistics_custom.jpg?raw=true)](../blob/master/output/help/img/statistics_custom.jpg?raw=true) |

See [details](6.-Statistics-charts).

Minor features
--------------

**Zoom in** card image by left-clicking it. Zoom out by left-clicking zoomed image.

**Showing _card back_ for _flipped_ cards or _meld pair_ / _melded_ card for meld cards.** Can be done by mouse scroll on zoomed card image.

**Undo/redo** changes in deck, filters and so on. Works even after closing the program and starting it again.

**Card text translations to all languages supported by Gatherer** (including russian, spanish, portugal and etc.) _**Temporarily unavailable, only card names are translated. Working on fix.**_

**Printing proxies** is supported by exporting deck to images printable on A4 paper

[![proxy](../blob/master/output/help/img/proxy.jpg?raw=true)](../blob/master/output/help/img/proxy.jpg?raw=true)

**Tooltips** on most user interface elements.

**This help** can also be considered an important feature

**Search result highlighting**

[![Filter buttons example](../blob/master/output/help/img/Filter_example.jpg?raw=true)](../blob/master/output/help/img/Filter_example.jpg?raw=true)

**Using images from Mtgdb.Gui in Forge.** With High Quality images enything gets prettier :) See [details](9.-Using-custom-images#export-images-to-forge)

**Using card images you already have with Mtgdb.Gui**, see [details](9.-Using-custom-images#i-already-have-card-images-somewhere-on-my-pc-how-do-i-make-mtgdbgui-use-them).

**Allways showing the last card added/removed to deck in search result.** Even if it doesn't matches filter. The people who used Magic Duel's online deck builder will understand me. It is such an annoying thing when you have a filter, then you remove a card, and you cannot quickly undo as the card disappears from search result. This is not going to happen in Mtgdb.Gui!