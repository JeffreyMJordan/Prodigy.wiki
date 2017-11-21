# Component Hierarchy

* App 
  * NavBar
  * Main Page 
    * Sign in modal 
    * Sign up modal
  * Footer 
  * Songs index container 
    * Songs index 
  * Song page
    * Song lyrics container (Wraps referent components around corresponding lyrics) 
      * Referent (Attached around the fragments as an anchor tag)
    * Annotations container (when a referent is clicked, the referent's annotations are displayed here)
      * Annotation
        * Upvote button
      * Comments 
      * Comment form 
  * Artist page 
  * Album page 
  * List Container
    * List (To be used for tracks, annotations, and comments)
      * List item
  

