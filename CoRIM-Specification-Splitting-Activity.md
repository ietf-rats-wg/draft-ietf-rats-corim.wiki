# Analysis of CoRIM Split
This document, provides a detail analysis of CoRIM Split reviewing the individual sections and provides a plan of action.

## Section specific Analysis

### Section 1: 
Introduction section needs to clearly state the modified scope of the existing document.
Need to refer to the subsequent document, where the further processing resides

Section 1.1 Remove out of context terms such as ACS.

### Section 2
Section 2 is considerably trimmed to focus on the section relevant to the existing document.
This section needs a bit of tidy up!!

### Section 3, 4, 5,6 & 7 
Analysis is under progress. On the first look these section defines the Triples and individual CDDL so no Major Impact is seen as such!!!


# Plan of Action

1. Evaluate Consensus via email to the RATs Mailing list and wait for notification from RATS Chairs for the Document Split moving Section 8 and Section 9 to a separate document. 
Once accomplished, move to point 2 onwards below.

2. Analyse github issues, how the issues are segregated based on the split, which one stays while which ones move.
For this create a label on every issue, that map to individual section (for 1 to 7) versus 8_9.

3. Repeat the process for existing PRs in the current repo.

4. Request/Create a new repository under rats-wg for the new document.

5. Move github issues relevant to Section 8 and Section 9 to the new repository. Close them on the existing repository post move.
Repeat the same for the existing PR's

6. Move the the entire document to the new repository first.

7. Produce a first Pull Request (on a branch) of CoRIM Core Specification Removing Section 8 & 9, Fully capturing all the details.
Remove unwanted CDDL, Tune MakeFile and  and ensure compilation is successful.

8. Get the required approval on 7 above.

7. Merge changes for section removal.

8. Focus on Re-working the new document in the New repository: 
Perform the following task.

8.1 Add Introduction
8.2 Clearly Mark the Scope
8.3 Redo relevant sections and move to Section 8 and 9 (from Old) to new sections.


9. Conduct two meetings - if required one for the CoRIM Info and Data Model, the other for Verifier Processing...







