# Syng Help Guide
##### For Desktop Version 1.4.0
##### Document Version 0.3.0

This guide outlines Syng's features and how to use them.

---

- [Tutorial](#tutorial)
   - [Navigation](#navigation)
   - [Syng Menu](#syng-menu)
   - [Search](#search)
   - [Reader](#yuedu)
   - [Bookmarks](#bookmarks)
   - [Study](#study)
   - [Tools](#tools)
   - [Large Characters and Stroke Order Animations](#large-characters-and-stroke-order-animations)
   - [Manage Lists](#manage-lists)
- How do I..?
   - [Create a custom list](#manage-lists)
   - [Add a word to a custom list](#word-action-buttons-and-information-tags-(search))
   - [Import a list](#action-bar-(bookmarks))
   - [View character animations](#large-characters-and-stroke-order-animations)
   - [Practice flashcards](#study)
   - [Take a quiz](#study)
   - [Take notes on a specific word](#notes)
   - [Convert between Simplified and Traditional characters](#character-converter)
   - [Get the Pinyin for a group of Chinese characters](#pinyinify)
   - [Turn Pinyin with tone numbers into Pinyin with tone marks](#prettify-pinyin)
   - [Read a block of Chinese text](#yuedu)
- [Known Issues](#known-issues)

---

## Tutorial
### Navigation
![Navigation Panel](https://github.com/sotch-pr35mac/syng/raw/master/assets/help-menu/navigation.png)

The main navigation of the app is on the left hand side. This tabbed navigation bar lets you switch between different “modes” of the app. 

The first navigation item in the list is the Syng Menu (词应). The Syng Menu contains information about Syng, and lets you access the Help Menu, view license information, report a bug, or donate to Syng. 

The second navigation item is Search. From the search screen you can query the dictionary in English, Chinese (both Traditional and Simplified), and Pinyin (both with and without tone marks). You can add words to bookmarks or other vocab lists, open the vocab list manager, or view stroke order animations from the search screen. For more information on the Search screen, you can go here to read more detailed documentation. 

The third navigation item is Reader. From the reader screen you can paste text from your clipboard or enter in a websie URL to read the Chinse text and get a popup dictionary when you click on a word.

The fourth navigation item is Bookmarks. From the Bookmarks screen, you can view your saved bookmarks, import or export bookmarks for backup. You can also view and manage your vocab lists, or import and export your lists for backup. You can save notes on the words you have added to your bookmarks or vocab lists here as well. For more information on the Bookmarks screen, you can go here to read more detailed documentation.

The fifth view is the Study screen. From the Study screen you have two options, first to study flashcards from your bookmarks or lists, or to take a Quiz generated from your any one of your lists or bookmarks. 

The sixth item in the navigation is the Tools screen. The Tools screen gives you access to a series of small, but helpful quick tools that you may need if you are studying Chinese. The first tool you can access is the Prettify Pinyin tool, this tool takes pinyin with tone numbers (ie ni3 hao3) and turns it into pinyin with tone marks (ie nǐ hǎo). The second tool on the tools screen is the Pinyinify tool. This tool lets you enter Chinese characters (in either Traditional or Simplified) and turns it into Pinyin with tone marks for you. The third tool is the Character Convert Tool, which lets you convert between Traditional and Simplified Chinese scripts. For more detailed information on the Tools screen, you can go here to read more information. 

### Syng Menu
The Syng Menu (词应) lets you access several house-keeping parts of the app. 
- About - Read about Syng and view acknowledgements
- Settings - _coming soon!_
- Licenses - View the license information for Syng and other technologies used in Syng
- Report a bug - Report a bug you have found to the maintainer of the app. __This requires a network connection.__
- Help - Read a help guide that will help you navigate around and use Syng like a pro.
- Donate - Donate to the developers through Ko-Fi. __This feautre requires a network connection__. 

### Search
The search section lets you query the Chinese dictionary using English, Traditional Chinese characters, Simplified Chinese characters, and Pinyin - both with and without tone numbers. The search section has several parts:
- [Search bar](#search-bar)
- [Search results](#search-results)
- [Word detail (search)](#word-detail-(search))
   - [Chinese representations](#chinese-representations)
   - [Word action buttons and information tags (search)](#word-action-buttons-and-information-tags-(search))
   - [Definitions](#definitions)
   - [Component characters](#component-characters)

#### Search bar
The search bar contains three main components. The first is the “Intended Latin Input” button. This button will display “PY” when searching in Pinyin (either with or without tone numbers), or “EN” when searching in English. You can click on this button to change your search from searching in English to searching in Pinyin, or vice versa. Syng will automatically guess that you are searching in Pinyin if your search term contains “zh” or a number next to a letter. If the guess is wrong, and you would like to override the guess, you can click the “PY” and it will search in English instead. 

The second component of the search bar is the input field. You can type in English, Traditional Chinese characters, Simplified Chinese characters, or Pinyin (both with and without tone marks). Syng will automatically determine if you are searching in Chinese characters or searching in English / Pinyin. There is no need to specify. You can enter up to 4000 characters in a single search. Searches need an exact match to display results. Misspelling a word could yield no results. 

When searching in English, the search terms to find a single Chinese word can be four English words long, for example “to put into practice” will yield results for Chinese words where the definition is “to put into practice”, but “to put something into practice” will search for the Chinese words with the definition “to put something into” and “practice”. 

When searching in Pinyin, you can search either with or without tone numbers, but cannot search with tone marks. To search a single, multiple syllable word in pinyin, don’t enter spaces between syllables. For example, to search for “中国” (zhong1guo2), type “zhong1guo2” instead of “zhong1 guo2” (with no space). This will search for all multi-syllable words with match “zhong1guo2”, where searching “zhong1 guo2” will perform two searches, one for words with the pinyin “zhong1” and one for words with the pinyin “guo2”. The same applies to searching pinyin without tone numbers (ie search “zhongguo” instead of “zhong guo”). 

The third and final section of the search bar is the search button. Clicking the search button will perform a search for whatever is in the search input field. You can also click the “Enter” key on your keyboard to initiate a search.

#### Search results
The search results are a list of entries in the dictionary that match your search terms.

#### Word detail (search)
The word detail page consists of four parts:
- [Chinese representations](#chinese-representations)
- [Word action buttons and information tags (search)](#word-action-buttons-and-information-tags-(search))
- [Definitions](#definitions)
- [Component characters](#component-characters)

##### Chinese representations
The are three ways the word is represented in Chinese. The first are the Simplified Chinese characters. The second, found in parenthesis directly to the right of the Simplified Chinese characters, are the Traditional Chinese characters. If the Traditional characters are the same as the Simplified characters, nothing will appear in parenthesis. Both these representations are color coded. These colors correspond to the tone of the character. Black represents “no-tone”, blue represents first tone, yellow represents second tone, red represents third tone, and green represents fourth tone. Finally under the two character representation, there is the Pinyin with tone marks for the character.

##### Word action buttons and information tags (search)
The word detail page has an action buttons section. These buttons allow you to perform certain actions with the current word. 

This dropdown allows you to add the current word to a vocab list, or to open to list manager to create or delete lists.

![Add to Custom List Dropdown](https://github.com/sotch-pr35mac/syng/raw/master/assets/help-menu/add-to-list-search.png)

This button will add the current word to your Bookmarks, where you can come back to it later in the Bookmarks section.

![Add to Bookmarks Button](https://github.com/sotch-pr35mac/syng/raw/master/assets/help-menu/add-to-bookmarks.png)

This button will open a separate window where you can view a larger representation of the character, in both Simplified and Traditional characters. From this window you can play the stroke order animation by pressing the Play button.

![View Large Characters Button](https://github.com/sotch-pr35mac/syng/raw/master/assets/help-menu/open-large-chars.png)

This is the “listen” button. Pressing it will play the audio of the character, this can be helpful with practicing tones. This features requires a network connection, and the button will not appear if you did not have a network connection when opening Syng. 

![Listen to Spoken Word Button](https://github.com/sotch-pr35mac/syng/raw/master/assets/help-menu/tts.png)

Under the action buttons, sometimes there will appear a tag with relevant information about the current word. For example, in the picture below, this tag appear on words that have an HSK level. This tag states that the current word is HSK Level 5. 

![HSK Label](https://github.com/sotch-pr35mac/syng/raw/master/assets/help-menu/hsk-label.png)

##### Definitions
This is where you can read the English definitions for the current Chinese word. If a definition contains “CL:”, this means there are the possible Measure Words for the character.

##### Component Characters
This section allows you to breakdown and inspect what characters make-up the current word.

### Reader
 The reader section allows you to read a block of text, either pasted in from your clipboard or from a URL, both with a popup dictioary. You can read text from your clipboard by pasting in text you have already copied into the input field on the "Clipboard" section of the reader screen. Then after clicking "Read from Clipboard" you will be taken to the reading mode. You can read more about reading mode [here](#reading-mode). To read text from a website, you can click on the "Web" tab and paste a URL into the input field, then click "Read from Web", and you will be taken to the reading mode with the text content of the website displayed. You can read more about the reading mode [here](#reading-mode). Note, reading text from a webpage requires a network connection. Also note, large bodies of text may take a while to load since word boundaries have to be determined. Please be patient.

#### Reading Mode
In reading mode you can click on any Chinese word, and the definition for this word will popup in the dictionary listing below. The clicked on word will be highlighted to let you know where the word starts and ends. From the dictionary listing at the bottom, you can inspect a word's definitions and pinyin, as well as add it to your bookmarks or a custom list, view larger version of the characters and see stroke order animations, or have the word spoken out-loud to you. To exit reading mode, click on "Exit Reader" in the action bar at the top.

### Bookmarks
The bookmarks section lets you refer back to characters that you have saved. You can also change to view a custom list by click the dropdown and selecting the list you would like to view, or you can also open the List Manager from this menu and create or delete lists. The Bookmarks section contains several parts:
- [Action bar (bookmarks)](#action-bar-(bookmarks))
- [List contents](#list-contents)
- [Word detail (bookmarks)](#word-detail-(bookmarks))
   - [Chinese representations](#chinese-representations)
   - [Word action buttons and information tags (bookmarks)](#word-action-buttons-and-information-tags-(bookmarks))
   - [Definitions](#definitions)
   - [Component characters](#component-characters)
   - [Notes](#notes)

#### Action bar (bookmarks)
The Bookmarks section action bar has several buttons. The first is a dropdown that lets you switch lists, or open the list manager to create new or custom lists. The next two buttons are Import and Export. Clicking the import button will allow you to import words into the current list you are viewing, and the export button will allow you to export the current list to be shared or saved. If the list you are currently viewing is Bookmarks, there will be a Clear Bookmarks button, that allows you to erase all the words in the Bookmarks list. 

![Bookmarks Action Bar](https://github.com/sotch-pr35mac/syng/raw/master/assets/help-menu/bookmarks-action-bar.png)

#### List contents
The next part of the Bookmarks section is the list contents. This is the list of all the words that are in the current list you are viewing. You can quickly search through this list for matching English, Pinyin, Simplified or Traditional characters by typing into the “Filter List” search field that appears at the top of the List Content.

![Bookmarks Section List Content](https://github.com/sotch-pr35mac/syng/raw/master/assets/help-menu/list-content.png)

#### Word detail (bookmarks)
##### Chinese representations (bookmarks)
[Click here to read about Chinese representations](#chinese-representations)

##### Word action buttons and information tags (bookmarks)
This button will remove the current word from the current list.

![Remove from Bookmarks Button](https://github.com/sotch-pr35mac/syng/raw/master/assets/help-menu/remove-from-bookmarks.png)

This button will open a separate window where you can view a larger representation of the character, in both Simplified and Traditional characters. From this window you can play the stroke order animation by pressing the Play button.

![Open Large Characters Window](https://github.com/sotch-pr35mac/syng/raw/master/assets/help-menu/open-large-chars.png)

This is the “listen” button. Pressing it will play the audio of the character, this can be helpful with practicing tones. This features requires a network connection, and the button will not appear if you did not have a network connection when opening Syng. 

![Listen to Spoken Word Button](https://github.com/sotch-pr35mac/syng/raw/master/assets/help-menu/tts.png)

Under the action buttons, sometimes there will appear a tag with relevant information about the current word. For example, in the picture below, this tag appear on words that have an HSK level. This tag states that the current word is HSK Level 5. 

![HSK Label](https://github.com/sotch-pr35mac/syng/raw/master/assets/help-menu/hsk-label.png)

##### Definitions (bookmarks)
[Click here to read more about definitions.](#definitions)

##### Component Characters (bookmarks)
[Click here to read more about component characters.](#component-characters)

##### Notes
In the Bookmarks section, you can write, save, and review notes for individual characters. To create a note on a character, open that character in the Bookmarks section, click on the notes dropdown below the definitions and click “Add Notes”. To update or delete a note follow the same steps and click “Edit”, if you which to delete a note, remove all the text from the text field and click “Save”. 

### Study
This section allows you to study flashcards of words in your lists or take a quiz based off the words in any one of your lists. 

#### Flashcards
To study flashcards, select a list from the dropdown menu, and then click “Study”. There are two main section of the Flashcards section: The action bar, and the card content. 

The action bar gives you buttons with the option to move to the previous card, the next card, or to flip the card. 

#### Quiz
To study a quiz, you should select a list from the dropdown menu, and then click “Generate Test”. The quiz has several sections, the first is the action bar and progress bars. 

When answering a question, the action bar has two buttons, one to skip the current question. Skipping a question will mark it as incorrect and move on. Another button is there to pause the quiz. You are only allowed 30 seconds to answer a single question. Clicking the pause button will pause the timer. When you resume, the timer will reset to 30 seconds. 

When you answer a question, whether correct, incorrect, or you ran out of time, a notification will appear in the upper right hand corner of Syng letting you know if you got the question correct or incorrect, and then display the answer. 

### Tools
The Syng Tools section has three tools:
- [Prettify Pinyin](#prettify-pinyin)
- [Pinyinify](#pinyinify)
- [Character converter](#character-converter)

#### Prettify Pinyin
This feature allows you to take Pinyin with tone numbers and convert it to Pinyin with tone marks. To do this you would first paste or type in your text with tone numbers. Then click "Prettify" and your pretty Pinyin should appear below.

The input format requires a space in-between every syllable to work properly. That means that "ni3 hao3" will work as expected, but "ni3hao3" will produce "nǐ3hao".

#### Pinyinify
This feature allows you to paste or type in Chinese characters (both Traditional and Simplified) and get back the Pinyin with tone marks. After pasting in text, just click "Pinyinify" and your Pinyin text should appear in the section below. 

#### Character converter
This feature lets you convert Traditional characters to Simplified, and Simplified characters to Traditional. To do this, first type or paste your text in the upper section, then choose conversion direction from the dropdown menu in the action bar (ie Tradtional --> Simplified / Simplified --> Traditional). Then click "Convert", your converted text should appear in the section below. 

### Large characters and stroke order animations
To view a larger version of a character or to watch the stroke order animation, navigate to your word of choice either through the search section or the bookmarks section. Then click on the "View Large Characters" button (picture below). This should bring up a new window with a larger version of the character. You can switch between Traditional and Simplified scripts at the top. To watch the stroke order animation, click the play button in the upper right hand corner. __Not all characters have stroke order animation support.__

### Manage lists
There are two ways to open the manage lists window:
1. Through the Bookmarks section. Click on the dropdown to chose a list and then click "Create New List".
2. Through the Search section. Open a word from the dictionary and click the list dropdown, then click "Create New List".

Through this window you can create new lists, and delete lists. When you delete a list, there is no way to recover the list, so make sure that you are deleting the correct list. The same list name cannot be used more than once. 

---

## Known Issues
- Alert dialogs display squares instead of text on Fedora Linux.
- Sometimes reading from webpages in Reader include some of the document's HTML code.