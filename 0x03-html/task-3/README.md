# Data Table &  scope  Attribute

   Why the table is real data:  The table lists Zen Cafe's actual weekly operating hours (days of the week alongside opening and closing times) so visitors know when the workspace is open, rather than using a table to arrange page layout.
   What  scope  tells a screen reader:   scope="col"  tells a screen reader that a header cell ( <th> ) labels the entire column beneath it ( Day ,  Open ,  Closes ), while  scope="row"  tells it that the header cell labels the entire horizontal row beside it ( Monday  through  Friday ). This allows assistive technology to announce the matching day and column header as a user moves cell by cell.

#  figure  and  figcaption  vs.  div  and  p 

   <figure>  and  <figcaption>  create an explicit semantic connection between an image (or media item) and its caption, whereas a  <div>  and  <p>  are generic containers with no built in relationship.
  Screen readers and search engines recognize  <figcaption>  as the direct caption describing the content inside  <figure> , making the page easier to understand and navigate.

# Video Fallback Behavior

  If a visitor's browser cannot play the  <video>  element or does not support the  video/mp4  format, the browser ignores the  <source>  tag and displays the fallback content written inside  <video> —in this case, the text description and a direct download link ( Download Recording.mp4 ) so the visitor can still save and watch the file locally.

# Media File Sources & Credits

    images/image.png  : Photo of Zen Cafe's entrance — *(state your source/credit, e.g., "Taken by the author" or "Freely licensed photo from [Site Name], by [Author]")*.
    images/image2.png  : Photo of Zen Cafe's indoor seating area — *(state your source/credit)*.
    media/Recording.mp4  : Short animation/screen recording of Zen Cafe (under 5 MB) — *(state your source/credit, e.g., "Recorded by the author")*.
    media/Masego   Unhinged.m4a   *(or your freely licensed audio file, under 5 MB)*: Background audio track — *(state your source/credit and license; make sure you swap in a self recorded or freely licensed track if this is a copyrighted commercial song, as required by Step 2)*.

# Why an  iframe  Source Must Be Trusted

  An  <iframe>  embeds an external webpage directly inside your site. If the source is untrusted, it can run malicious JavaScript inside its frame, display deceptive or phishing content that looks like part of your page, redirect users, or track visitor activity without permission.