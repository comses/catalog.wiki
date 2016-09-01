## Protocol for tagging papers

Log in to https://catalog.comses.net/publication/workflow/

You will see something like:

![Dashboard](/comses/catalog/wiki/images/dashboard.png)

Click on the `Curate` link on the top navbar. and you'll see all the publications assigned for you to tag:

![Assigned publications](/comses/catalog/wiki/images/assigned-publications.png)

Click on any of these publications to start processing it.

### Find the fulltext for the publication

A good starting point is to click the `Find on Google Scholar` link and then search for the full text. If that does not work you may be able to access the paper by searching the ASU Libraries link also. If you're unable to access the text of the paper, add a note and Flag the paper.

### Skim the paper
Does the paper base its findings on a computational model? Does it describe a computational model? False positives include review papers and "meta" papers that discuss methodologies for model development. 

If the answer is NO, change the status to “INVALID” on the following page.

If the answer is YES try to locate the following data:

#### Corresponding author

Find the corresponding author (they will sometimes have a small envelope icon next to their name, or they will be listed explicitly as the corresponding author). Enter their name in the `Contact author name` field, and their email in the `Contact email` field.

#### Model source code
Does the paper make reference to the model source code being available? Sometimes a link is provided in the paper, referring to an online appendix, or a webpage of the author. Check if these pages still exist. 
If the paper says that the code is available at http://www.princton.edu/~jsmith/mymodel.html try to visit that URL in your browser. 
If the link gives a 404 error or does not contain the actual source code for the model, click the `Add Note` button at the top right of the screen and add a note that states that there was a URL listed but it did not resolve properly. Please include the broken URL as well in the note.

Otherwise, enter the URL to the source code in the `Code archive url` field, e.g., `https://www.princton.edu/~jsmith/mymodel.html`

If you cannot locate a URL for the model code, leave the entry for `Code archive URL` blank.

#### Platform
The modeling platform is the programming language and framework used to implement the model. Common modeling platforms include NetLogo and RePast, a more comprehensive list is maintained at https://www.openabm.org/page/modeling-platforms

If there is no platform listed, a paper may list the *programming language* used to implement the model, this
could be something like `Java, Python, Visual Basic, C, C++, C#`, etc.

If you don't find any platform or programming language information, leave this field blank.

NOTE: This is an autocomplete field, please look for and use existing values instead of creating new ones. You can also enter multiple values.

#### Sponsor
The sponsor is the funding agency or organization that provided funds to conduct the research. This information is typically listed in the acknowledgements. If there are multiple sponsors, create multiple tags. 

There is no need to list specific grant numbers. If a specific branch of the funding agency is listed, enter the broader funding agency, so if you see something like `National Institutes of Health Small Business Innovative Research (SBIR)` just enter `National Institutes of Health`.

NOTE: This is an autocomplete field, please look for and use existing values instead of creating new ones. You can also enter multiple values.

#### Model Documentation Protocol
The ODD is a structured narrative to organize the model description. The model description follows a systematic sequence of items (typically using the heading names as listed in the Figure below). First it discusses the purpose of the model, then the state variables, then the process overview, etc.

![ODD Protocol Headings](/comses/catalog/wiki/images/odd.png)

Other documentation protocols include [flow charts](https://en.wikipedia.org/wiki/Flowchart),
[UML](https://en.wikipedia.org/wiki/Unified_Modeling_Language), or
[pseudocode](https://en.wikipedia.org/wiki/Pseudocode)


#### Finalize the status

When you have finished all the entries and you have a url for the model code, you can change the status to `COMPLETE: Reviewed and verified by CoMSES`

If you have any questions about the publication or are unsure about it, change the status to `Flagged for Additional CoMSES Review` and use `Add Notes` to record your questions.

If the model code is not available, change the status to `NEEDS_AUTHOR_REVIEW: Curator has reviewed publication, requires author intervention`
