## Protocol for tagging papers

Log in to https://catalog.comses.net/publication/workflow/

You will see something like:

(attach screenshot later)

It shows that 29 untagged publications are assigned to me for tagging.

Select a paper from the list and you get something like:

(attach screenshot)

Find the text of this paper online. A good starting point is to click the `Find on Google Scholar` link or the title header, it will search Google Scholar for articles that match the paper title. Google Scholar will often provide links to the paper. If you're unable to access the text of the paper, add a note and Flag the paper.

### If you can read the paper
Does the paper base its findings on a computational model? Does it describe a computational model? False positives include review papers and "meta" papers that discuss methodologies for model development.

If the answer is NO, change the status to “Invalid Publication” on the following page.

If the answer is YES fill in the following data:

Find the corresponding author (they usually have a little envelope icon next to their name, or it will be listed explicitly). Enter their name in the `Contact author name` field, and their email in the `Contact email` field.

Does the paper make reference to the model source code being available? Sometimes a link is provided in the paper, referring to an online appendix, or a webpage of the author. Check whether these pages still exist. 
For example, if the code is available at http://www.princton.edu/~jsmith/mymodel.html first check whether the URL still works. If the link does not work click the `Add Note` button at the top right of the screen and add a note that states that there was a URL listed but it did not resolve properly. Please include the broken URL as well in the note.

Otherwise, enter the full URL in the `Code archive url` field, e.g., `https://www.princton.edu/~jsmith/mymodel.html`

If you cannot locate a URL for the model code, leave the entry for `Code archive URL` blank.

If there information in the paper what kind of platform the model is developed in? This could be NetLogo, Repast, Java, Visual Basic, etc. If you don't find any platform information, enter "Unknown".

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

> `Model Documentation: None`


When you have finished all the entries and you have a url for the model code, you can change the status to “Tagging Complete, Code Archived”

If you have any questions about the publication or are unsure about it, change the status to “Flagged for Additional CoMSES Review” and use "Add Notes" to record your questions.

If the model code is not available online, change the status to “Tagging Complete, Needs Author input”