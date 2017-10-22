Mtgdb.Gui is a *Windows* application to search MTG cards, build decks and keep track of collection. It is **free** and **opensource**.

[Download link](http://goo.gl/LuC6ce)

[Forum thread](http://goo.gl/VXv71n) to get support or sumbit your feedback

Major features
--------------

| Feature                                                 | Details                                                              | Illustration |
|---------------------------------------------------------|----------------------------------------------------------------------|--------------|
| _**Up to date database**_                               | contains all MTG sets up to *Ixalan* and *Commander 2017*            | [![Mtgdb.Gui user interface](../raw/master/output/help/img/Ixalan_small.jpg)](../raw/master/output/help/img/Ixalan_small.jpg) |
| _**Built-in update**_                                   | images, data and the program itself are updated from `Update` window | [![update](../raw/master/output/help/img/update_window.jpg)](../raw/master/output/help/img/update_window.jpg)                 |
| **Import collection from _Magic The Gathering Online_** | You can also Load and save *decks* in MTGO-compatible format. [details](2.2-Import-collection-&-decks-from-Magic-The-Gathering-Online) |  |
| **Drag-n-drop and copy-paste deck to _instantly import deck from websites_** | and external applications. [details](2.1-Drag-n-drop-and-paste-from-Clipboard-to-import-decks-from-websites) |  |
| _**Deck editor**_                                       | See [details](2.-Deck-and-Collection-Editor)                         |  |
| _**Collection editor**_                                 | to track the cards you own. [details](2.-Deck-and-Collection-Editor) |  |
| Supported deck formats                                  | [Forge](http://www.slightlymagic.net/forum/viewforum.php?f=26), [Magarena](http://www.slightlymagic.net/forum/viewforum.php?f=82), [XMage](https://www.slightlymagic.net/forum/viewforum.php?f=70), [Magic The Gathering Online](../wiki/2.2-Import-collection-&-decks-from-Magic-The-Gathering-Online), [Cockatrice](https://cockatrice.github.io/) supports the deck format used by Magarena. To enable compatibility with [Riiak's DotP 2014 Deck Builder v1.5.0.3](https://www.slightlymagic.net/forum/viewtopic.php?f=99&t=10999) I posted a patched version of it [here](https://www.slightlymagic.net/forum/viewtopic.php?f=99&t=10999&start=270#p213467). The patched version supports Forge deck format.  |  |
| _**Filters**_                                           |                                                                      |              |
| one-click *filter buttons*                              | let you instantly filter cards by common properties such as abilities `Flying`, `Haste`, type, manacost and so on. [details](3.-Filter-buttons) | [![filter buttons](../raw/master/output/help/img/filter_buttons.jpg)](../raw/master/output/help/img/filter_buttons.jpg) |
| search by text                                          | in [Lucene query language](https://lucene.apache.org/core/2_9_4/queryparsersyntax.html). Search string supports _syntax highlighting_ and _intellisense_. Intellisense uses *fuzzy* text matching. If you would type _nevin**i**ra_ and press `Ctrl`+`SPACE` the first suggested variant would be _Nevin**y**rral_. [details](4.1-Search-syntax) | [![search intellisense](../raw/master/output/help/img/search_intellisense.jpg)](../raw/master/output/help/img/search_intellisense.jpg) |
| filter by legality                                      |                                                                      | [![filter legality](../raw/master/output/help/img/filter_legality.jpg)](../raw/master/output/help/img/filter_legality.jpg)    |
| filter by cards in your collection                      | to show in search result only cards you own                          | [![filter manager](../raw/master/output/help/img/filter_manager.jpg)](../raw/master/output/help/img/filter_manager.jpg)       |
| filter by cards in your deck                            | to show in search result only cards in current deck                  | [![filter manager](../raw/master/output/help/img/filter_manager.jpg)](../raw/master/output/help/img/filter_manager.jpg)       |
| choose between AND / OR operators to combine filters    | [details](3.-Filter-buttons#combining-buttons-with-other-filters)    | [![filter manager](../raw/master/output/help/img/filter_manager.jpg)](../raw/master/output/help/img/filter_manager.jpg)       |
| show or hide card duplicates in search result           | Namesakes can be confusing when creating a deck or building some statistics. But sometimes you want to put into your deck a specific version of a beautiful island. Check `Show duplicates` button to show all variants of a card. | [![show duplicates](../raw/master/output/help/img/show_duplicate.jpg)](../raw/master/output/help/img/show_duplicate.jpg) |
| _**Sort**_                                              | by most fields, sort by *multiple* fields. [details](5.-Sort)        | [![sort](../raw/master/output/help/img/sort.jpg)](../raw/master/output/help/img/sort.jpg)                                     |
| _**Statistics charts**_                                 | [details](6.-Statistics-charts)                                      | [![mana curve](../raw/master/output/help/img/statisitcs_manacurve.jpg)](../raw/master/output/help/img/statisitcs_manacurve.jpg) [![deck price](../raw/master/output/help/img/statistics_deck_price.jpg)](../raw/master/output/help/img/statistics_deck_price.jpg) [![custom report](../raw/master/output/help/img/statistics_custom.jpg)](../raw/master/output/help/img/statistics_custom.jpg) |

Minor features
--------------

| feature                                                                             | details                                                        | illustration |
|-------------------------------------------------------------------------------------|----------------------------------------------------------------|--------------|
| Zoom                                                                                | see [details](6.-Zoom)                                         | [![zoom](../raw/master/output/help/img/Ixalan_small.jpg)](../raw/master/output/help/img/Ixalan_small.jpg) |
| Showing *card back* for flipped cards or *meld pair* / *melded* card for meld cards | see [details](6.-Zoom)                                         |              |
| Undo/redo changes in deck, filters and so on                                        | Works even after closing the program and starting it again.    |              |
| Card text translations to all languages supported by Gatherer                       | including russian, spanish, portugal and etc. _**Temporarily unavailable, only card names are translated. Working on fix.**_ |  |
| Printing proxies                                                                    | is supported by exporting deck to images printable on A4 paper | [![proxy](../raw/master/output/help/img/proxy.jpg)](../raw/master/output/help/img/proxy.jpg) |
| Tooltips                                                                            | on most user interface elements                                |  |
| Search result highlighting                                                          |                                                                | [![Filter buttons example](../raw/master/output/help/img/Filter_example.jpg)](../raw/master/output/help/img/Filter_example.jpg) |
| Using images from Mtgdb.Gui in Forge                                                | With High Quality images enything gets prettier :) See [details](9.-Using-custom-images#export-images-to-forge)              |  |
| Using card images you already have with Mtgdb.Gui                                   | See [details](9.-Using-custom-images#i-already-have-card-images-somewhere-on-my-pc-how-do-i-make-mtgdbgui-use-them)          |  |
| Allways showing the last card added/removed to deck in search result                | even if it doesn't matches filter. The people who used Magic Duel's online deck builder will understand me. It is such an annoying thing when you have a filter, then you remove a card, and you cannot quickly undo as the card disappears from search result. This is not going to happen in Mtgdb.Gui! |  |
| This help                                                                           | can also be considered a feature worth mentioning              |              |