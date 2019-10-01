_etyma_ is a data visualization tool that provides a fun and interactive way to learn about the relationship between English words and their roots. The study and description of the historical development of words and their meanings is called 'etymology', a classical Greek word for 'the study of true forms'. _etyma_ employs Javascript, HTML, and CSS, as well as D3, a JavaScript data visualization library, to help give form to etymology's own.

### Functionality and MVPs

With the data visualization, users will search _etyma_ by entering an English word as a starting point; there will also be several interesting suggested words to begin searching with the tool. Upon searching, the search term will appear as a node in the visualization graph near the bottom center. In "tree"-like form above the word, users will be able to view the full etymological history of the word going back to its Old English/French/Latin/Greek/other roots. I also hope to either display automatically, or give the choice to display, other words that share root words with the query term ("cognates", in linguistic terms). In addition, users will be able to click on another node in the tree (in any language) in order to center the graph around that word and display the etymological nodes above and below that word. As a comparison, see www.visualthesaurus.com, for a network-based visualization of English synonymy.

1. Users will be able to search a word in _etyma_ and view a node tree displaying its etymological ancestors and descendants.

2. When users click another node on the graph, the tool will center that word (whether English or another language) and display its etymological relationships. Users may also click to the word's Wiktionary page.

3. Using the D3.js library, the etymological relationships will display in a visually appealing way, ideally with a subtle movement of the graph nodes immediately upon search that slow to a stop after a few seconds (cf. Visual Theasaurus).

4. There are several example words for users to click on in order to get their etymological exploration started.

Additionally, _etyma_ will consist of:

5. A production README describing the project.

6. An about sidebar explaining the purpose and use of _etyma_.


### Wirefames

This app will consist of a single screen consisting of a narrow sidebar that contains both the explanation of the app and its functionality as well as the search bar, with the majority of the screen devoted to displaying the etymological tree for the query term. The sidebar will also contain nav links to my LinkedIn, the Github repository, and the site of the creator of the dataset. The search bar may include a dropdown to select the language in which one may search (see Bonus MVPs). There also may be an option for choosing the size of the graph depicted (again, see Bonus MVPs). An additional Bonus feature may be the selection of different color schemes, or the providing of additional information for each node of the tree, perhaps culled from the Wiktionary page of any given entry.


### Architecture and Technologies

This project will be implemented using the following technologies:

 - JavaScript for basic functionality and logic
 - The D3.js JavaScript library for visually compelling, interactive data visualizations
 - Depending on speed and space, this project may require me to use Google Firebase for a small backend
 - I may or may not end up calling the Merriam-Webster dictionary API for additional information on English words


**BONUS FEATURES**

 - There is both a zoomed-in view (the view described above), as well as a zoomed-out, radial view that shows that shows the full set of words that are etymologically related to the query term.

 - Users can search by not only English words, but by words in other languages (e.g. Spanish, French, Latin, Greek)

 - Unobtrusive background audio that can also be muted