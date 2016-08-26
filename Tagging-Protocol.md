## Protocol for tagging papers

Log in to https://catalog.comses.net/publication/workflow/

You will see something like:

(attach screenshot later)

It shows that 29 untagged publications are assigned to me for tagging.

Select a paper from the list and you get something like:

(attach screenshot)

Find the text of this paper online. A good starting point is to click the `Find on Google Scholar` link or the title header, it will search Google Scholar for articles that match the paper title. Google Scholar will often provide links to the paper. If you're unable to access the text of the paper, add a note and Flag the paper.

### If you can read the paper
Check whether the paper describes a computational model, such as an agent-based model? 

If the answer is NO you change the status to “Invalid Publication” on the following page.

If the answer is YES fill in the following data:

Find the corresponding author (they usually have a little envelope icon next to their name, or it will be listed explicitly). Enter their name in the `Contact author name` field, and their email in the `Contact email` field.

Is there information in the paper whether the code is available? If the code is available online provide the full URL to the code. For example, if the code is available at http://www.princton.edu/~jsmith/mymodel.html first check whether the link works. If the link does not work click the `Add Note` button at the top right of the screen and add a note that states that there was a URL listed but it did not resolve properly. Please include the broken URL as well in the note.

> `Code archive url: <www.princton.edu/~jsmith/mymodel.html>`

If you cannot locate a URL for the model code, leave the entry for the Code archive URL blank.

Sometimes a link is provided in the paper, referring to an online appendix, or a webpage of the author. Check whether these pages still exist. If it does not exist, we do not consider that the code is available. You can make a note about this by clicking on the blue button `Add Note:`

If there information in the paper what kind of platform the model is developed in? This could be Netlogo, Repast, Java, Virtual Basic, etc. If you don't find any platform information, enter "Unknown".

> `Platforms: NetLogo `

or 

> `Platforms: Unknown`

Is there information about the sponsors of the project? This information is typically in the acknowledgements. If there are multiple sponsors, create multiple tags. 

Example:

> `Sponsors: National Science Foundation`

NOTE: The Platforms and Sponsors fields can store multiple values, and will autocomplete as you type things in. 

Does the model description in the paper follow a particular protocol? At the moment we mainly want to check whether people use the ODD protocol or not. In some cases people use a different protocol, like UML.

> `Model Documentation: ODD`

or

> `Model Documentation: none`


When you have finished all the entries and you have a url for the model code, you can change the status to “Tagging Complete, Code Archived”

If you have any questions about the publication or are unsure about it, change the status to “Flagged for Additional CoMSES Review” and use "Add Notes" to record your questions.

If you have no url for the model code you change the status to “Tagging Complete, Needs Author input”