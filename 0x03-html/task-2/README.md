# Heading Outlines

##  index.html 
 *  h1 : Welcome to Zen Cafe
   *  h2 : A little on us
   *  h2 : Come to our location

##  about.html 
 *  h1 : About Zen Cafe
   *  h2 : General
   *  h2 : Our Mission
     *  h3 : Values

##  schedule.html 
 *  h1 : Zen Cafe Schedule
   *  h2 : Weekly Opening Hours
   *  h2 : Study &amp; Workshop Sessions

##  register.html 
 *  h1 : Register at Zen Cafe
   *  h2 : Membership Tiers
   *  h2 : Visitor Registration

# Semantic Elements &  div  Justifications

##  index.html 
 *   section  ("A little on us"):  Groups the introductory overview, photos, and plan link that introduce the cafe on the home page.
 *   section  ("Come to our location"):  Groups the location link, operating days, amenities, and service tier lists into one thematic block.


##  about.html 
 *   section  ("General"):  Groups the general background section under its own heading so the page outline is clear.
 *   article  (inside "General"):  Contains a self *contained overview of what Zen Cafe is that makes sense independently.
 *   section  ("Our Mission"):  Groups the cafe's mission statement into a distinct topic area with its own heading.
 *   article  (inside "Our Mission"):  Holds the standalone mission statement describing how the cafe supports university students.
 *   aside  ("Values"):  Presents Zen Cafe's core values as related supporting information that can be read separately from the main narrative.


# strong vs b and em vs i

-   strong  vs.  b :   <strong>  marks text with strong importance, seriousness, or urgency (which screen readers can convey semantically), whereas  <b>  only styles text in bold to draw visual attention without adding extra semantic meaning.
-   em  vs.  i :   <em>  indicates stress emphasis that changes how a sentence is read or understood, whereas  <i>  sets text in an alternate voice or mood (such as a foreign phrase, technical term, or thought) without stressing it.

# How  title  and  meta description  Appear in Search Results

 * Search engines typically display the page's  <title>  as the main clickable blue headline link on the search engine results page (SERP).
 * The  <meta name="description">  often appears directly below that title as the short summary snippet explaining what the page offers, though search engines may shorten it or pull a different excerpt from the page if it better matches a user's search query.