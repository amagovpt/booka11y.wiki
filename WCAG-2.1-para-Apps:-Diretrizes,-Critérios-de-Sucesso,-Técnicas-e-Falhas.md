Principle 1 – Perceivable
Information and user interface components must be presentable to users in ways they can perceive.

Guideline 1.1 – Text Alternatives
Provide text alternatives for any non-text content so that it can be changed into other forms people need, such as large print, braille, speech, symbols or simpler language.
1.1.1
Non-text Content
Level A
All non-text content that is presented to the user has a text alternative that serves the equivalent purpose, except for the situations listed below.  Show full description

[ Understanding 1.1.1](https://www.w3.org/WAI/WCAG21/Understanding/non-text-content.html)
 Hide techniques and failures for 1.1.1
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.1.1
Note: Other techniques may also be sufficient if they meet the success criterion. See [Understanding Techniques.](https://www.w3.org/TR/2014/NOTE-UNDERSTANDING-WCAG20-20140916/understanding-techniques.html#understanding-techniques)

Situation A: If a short description can serve the same purpose and present the same information as the non-text content:
G94: Providing short text alternative for non-text content that serves the same purpose and presents the same information as the non-text content
Short text alternative techniques for Situation A:
ARIA6: Using aria-label to provide labels for objects
ARIA10: Using aria-labelledby to provide a text alternative for non-text content
G196: Using a text alternative on one item within a group of images that describes all items in the group
H2: Combining adjacent image and text links for the same resource
H35: Providing text alternatives on applet elements
H37: Using alt attributes on img elements
H53: Using the body of the object element
H86: Providing text alternatives for ASCII art, emoticons, and leetspeak
Situation B: If a short description can not serve the same purpose and present the same information as the non-text content (e.g., a chart or diagram):
G95: Providing short text alternatives that provide a brief description of the non-text content
Short text alternative techniques for Situation B:
ARIA6: Using aria-label to provide labels for objects
ARIA10: Using aria-labelledby to provide a text alternative for non-text content
G196: Using a text alternative on one item within a group of images that describes all items in the group
H2: Combining adjacent image and text links for the same resource
H35: Providing text alternatives on applet elements
H37: Using alt attributes on img elements
H53: Using the body of the object element
H86: Providing text alternatives for ASCII art, emoticons, and leetspeak
Long text alternative techniques for Situation B:
ARIA15: Using aria-describedby to provide descriptions of images
G73: Providing a long description in another location with a link to it that is immediately adjacent to the non-text content
G74: Providing a long description in text near the non-text content, with a reference to the location of the long description in the short description
G92: Providing long description for non-text content that serves the same purpose and presents the same information
H45: Using longdesc
H53: Using the body of the object element
Situation C: If non-text content is a control or accepts user input:
G82: Providing a text alternative that identifies the purpose of the non-text content
Text alternative techniques for controls and input for Situation C:
ARIA6: Using aria-label to provide labels for objects
ARIA9: Using aria-labelledby to concatenate a label from several text nodes
H24: Providing text alternatives for the area elements of image maps
H30: Providing link text that describes the purpose of a link for anchor elements
H36: Using alt attributes on images used as submit buttons
H44: Using label elements to associate text labels with form controls
H65: Using the title attribute to identify form controls when the label element cannot be used
Situation D: If non-text content is time-based media (including live video-only and live audio-only); a test or exercise that would be invalid if presented in text; or primarily intended to create a specific sensory experience:
Providing a descriptive label
Short text alternative techniques for Situation D:
ARIA6: Using aria-label to provide labels for objects
ARIA10: Using aria-labelledby to provide a text alternative for non-text content
G196: Using a text alternative on one item within a group of images that describes all items in the group
H2: Combining adjacent image and text links for the same resource
H35: Providing text alternatives on applet elements
H37: Using alt attributes on img elements
H53: Using the body of the object element
H86: Providing text alternatives for ASCII art, emoticons, and leetspeak
ARIA6: Using aria-label to provide labels for objects
ARIA10: Using aria-labelledby to provide a text alternative for non-text content
G68: Providing a short text alternative that describes the purpose of live audio-only and live video-only content
Short text alternative techniques for Situation D:
ARIA6: Using aria-label to provide labels for objects
ARIA10: Using aria-labelledby to provide a text alternative for non-text content
G196: Using a text alternative on one item within a group of images that describes all items in the group
H2: Combining adjacent image and text links for the same resource
H35: Providing text alternatives on applet elements
H37: Using alt attributes on img elements
H53: Using the body of the object element
H86: Providing text alternatives for ASCII art, emoticons, and leetspeak
G100: Providing a short text alternative which is the accepted name or a descriptive name of the non-text content
Short text alternative techniques for Situation D:
ARIA6: Using aria-label to provide labels for objects
ARIA10: Using aria-labelledby to provide a text alternative for non-text content
G196: Using a text alternative on one item within a group of images that describes all items in the group
H2: Combining adjacent image and text links for the same resource
H35: Providing text alternatives on applet elements
H37: Using alt attributes on img elements
H53: Using the body of the object element
H86: Providing text alternatives for ASCII art, emoticons, and leetspeak
Situation E: If non-text content is a CAPTCHA:
[G143: Providing a text alternative that describes the purpose of the CAPTCHA ](https://www.w3.org/WAI/WCAG21/Techniques/general/G143.html)AND G144: Ensuring that the Web Page contains another CAPTCHA serving the same purpose using a different modality
Situation F: If the non-text content should be ignored by assistive technology:
Implementing or marking the non-text content so that it will be ignored by assistive technology
Techniques to indicate that text alternatives are not required for Situation F:
C9: Using CSS to include decorative images
H67: Using null alt text and no title attribute on img elements for images that AT should ignore
Failures for Success Criterion 1.1.1
F3: Failure of Success Criterion 1.1.1 due to using CSS to include images that convey important information
F13: Failure of Success Criterion 1.1.1 and 1.4.1 due to having a text alternative that does not include information that is conveyed by color differences in the image
F20: Failure of Success Criterion 1.1.1 and 4.1.2 due to not updating text alternatives when changes to non-text content occur
F30: Failure of Success Criterion 1.1.1 and 1.2.1 due to using text alternatives that are not alternatives (e.g., filenames or placeholder text)
F38: Failure of Success Criterion 1.1.1 due to not marking up decorative images in HTML in a way that allows assistive technology to ignore them
F39: Failure of Success Criterion 1.1.1 due to providing a text alternative that is not null (e.g., alt="spacer" or alt="image") for images that should be ignored by assistive technology
F65: Failure of Success Criterion 1.1.1 due to omitting the alt attribute or text alternative on img elements, area elements, and input elements of type "image"
F67: Failure of Success Criterion 1.1.1 and 1.2.1 due to providing long descriptions for non-text content that does not serve the same purpose or does not present the same information
F71: Failure of Success Criterion 1.1.1 due to using text look-alikes to represent text without providing a text alternative
F72: Failure of Success Criterion 1.1.1 due to using ASCII art without providing a text alternative
[ SHARE](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#non-text-content)[ BACK TO TOP](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#top)
Guideline 1.2 – Time-based Media
Provide alternatives for time-based media.
1.2.1
Audio-only and Video-only (Prerecorded)
Level A
For prerecorded audio-only and prerecorded video-only media, the following are true, except when the audio or video is a media alternative for text and is clearly labeled as such:  Hide full description

Prerecorded Audio-only: An alternative for time-based media is provided that presents equivalent information for prerecorded audio-only content.

Prerecorded Video-only: Either an alternative for time-based media or an audio track is provided that presents equivalent information for prerecorded video-only content.

[ Understanding 1.2.1](https://www.w3.org/WAI/WCAG21/Understanding/audio-only-and-video-only-prerecorded.html)
 Hide techniques and failures for 1.2.1
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.2.1
Note: Other techniques may also be sufficient if they meet the success criterion. See [Understanding Techniques.](https://www.w3.org/TR/2014/NOTE-UNDERSTANDING-WCAG20-20140916/understanding-techniques.html#understanding-techniques)

Situation A: If the content is prerecorded audio-only:
G158: Providing an alternative for time-based media for audio-only content
Situation B: If the content is prerecorded video-only:
G159: Providing an alternative for time-based media for video-only content
G166: Providing audio that describes the important video content and describing it as such
Failures for Success Criterion 1.2.1
F30: Failure of Success Criterion 1.1.1 and 1.2.1 due to using text alternatives that are not alternatives (e.g., filenames or placeholder text)
F67: Failure of Success Criterion 1.1.1 and 1.2.1 due to providing long descriptions for non-text content that does not serve the same purpose or does not present the same information
[ SHARE](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#audio-only-and-video-only-prerecorded)[ BACK TO TOP](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#top)
1.2.2
Captions (Prerecorded)
Level A
Captions are provided for all prerecorded audio content in synchronized media, except when the media is a media alternative for text and is clearly labeled as such.

[ Understanding 1.2.2](https://www.w3.org/WAI/WCAG21/Understanding/captions-prerecorded.html)
 Hide techniques and failures for 1.2.2
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.2.2
Note: Other techniques may also be sufficient if they meet the success criterion. See [Understanding Techniques.](https://www.w3.org/TR/2014/NOTE-UNDERSTANDING-WCAG20-20140916/understanding-techniques.html#understanding-techniques)

G93: Providing open (always visible) captions
G87: Providing closed captions
G87: Providing closed captions
SM11: Providing captions through synchronized text streams in SMIL 1.0
SM12: Providing captions through synchronized text streams in SMIL 2.0
H95: Using the track element to provide captions
Failures for Success Criterion 1.2.2
F8: Failure of Success Criterion 1.2.2 due to captions omitting some dialogue or important sound effects
F75: Failure of Success Criterion 1.2.2 by providing synchronized media without captions when the synchronized media presents more information than is presented on the page
F74: Failure of Success Criterion 1.2.2 and 1.2.8 due to not labeling a synchronized media alternative to text as an alternative
[ SHARE](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#captions-prerecorded)[ BACK TO TOP](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#top)
1.2.3
Audio Description or Media Alternative (Prerecorded)
Level A
An alternative for time-based media or audio description of the prerecorded video content is provided for synchronized media, except when the media is a media alternative for text and is clearly labeled as such.

[ Understanding 1.2.3](https://www.w3.org/WAI/WCAG21/Understanding/audio-description-or-media-alternative-prerecorded.html)
 Hide techniques and failures for 1.2.3
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.2.3
Note: Other techniques may also be sufficient if they meet the success criterion. See [Understanding Techniques.](https://www.w3.org/TR/2014/NOTE-UNDERSTANDING-WCAG20-20140916/understanding-techniques.html#understanding-techniques)

G69: Providing an alternative for time based media
G58: Placing a link to the alternative for time-based media immediately next to the non-text content
Linking to the alternative for time-based media using one of the following techniques
H53: Using the body of the object element
G78: Providing a second, user-selectable, audio track that includes audio descriptions
[G78: Providing a second, user-selectable, audio track that includes audio descriptions ](https://www.w3.org/WAI/WCAG21/Techniques/general/G78.html)AND
G173: Providing a version of a movie with audio descriptions
SM6: Providing audio description in SMIL 1.0
SM7: Providing audio description in SMIL 2.0
Using any player that supports audio and video
G8: Providing a movie with extended audio descriptions
SM1: Adding extended audio description in SMIL 1.0
SM2: Adding extended audio description in SMIL 2.0
Using any player that supports audio and video
G203: Using a static text alternative to describe a talking head video
 SHARE BACK TO TOP
1.2.4
Captions (Live)
Level AA
Captions are provided for all live audio content in synchronized media.

 Understanding 1.2.4
 Hide techniques and failures for 1.2.4
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.2.4
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G9: Creating captions for live synchronized media AND G93: Providing open (always visible) captions
G9: Creating captions for live synchronized media AND G87: Providing closed captions
G9: Creating captions for live synchronized media
SM11: Providing captions through synchronized text streams in SMIL 1.0
SM12: Providing captions through synchronized text streams in SMIL 2.0
AND G87: Providing closed captions
SM11: Providing captions through synchronized text streams in SMIL 1.0
SM12: Providing captions through synchronized text streams in SMIL 2.0
 SHARE BACK TO TOP
1.2.5
Audio Description (Prerecorded)
Level AA
Audio description is provided for all prerecorded video content in synchronized media.

 Understanding 1.2.5
 Hide techniques and failures for 1.2.5
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.2.5
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G78: Providing a second, user-selectable, audio track that includes audio descriptions
[G78: Providing a second, user-selectable, audio track that includes audio descriptions ](https://www.w3.org/WAI/WCAG21/Techniques/general/G78.html)AND
G173: Providing a version of a movie with audio descriptions
SM6: Providing audio description in SMIL 1.0
SM7: Providing audio description in SMIL 2.0
Using any player that supports audio and video
G8: Providing a movie with extended audio descriptions
SM1: Adding extended audio description in SMIL 1.0
SM2: Adding extended audio description in SMIL 2.0
Using any player that supports audio and video
G203: Using a static text alternative to describe a talking head video
[ SHARE](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#audio-description-or-media-alternative-prerecorded)[ BACK TO TOP](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#top)
1.2.6
Sign Language (Prerecorded)
Level AAA
Sign language interpretation is provided for all prerecorded audio content in synchronized media.

 Understanding 1.2.6
 Hide techniques and failures for 1.2.6
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.2.6
Note: Other techniques may also be sufficient if they meet the success criterion. See [Understanding Techniques.](https://www.w3.org/TR/2014/NOTE-UNDERSTANDING-WCAG20-20140916/understanding-techniques.html#understanding-techniques)

G54: Including a sign language interpreter in the video stream
G81: Providing a synchronized video of the sign language interpreter that can be displayed in a different viewport or overlaid on the image by the player
SM13: Providing sign language interpretation through synchronized video streams in SMIL 1.0
SM14: Providing sign language interpretation through synchronized video streams in SMIL 2.0
 SHARE BACK TO TOP
1.2.7
Extended Audio Description (Prerecorded)
Level AAA
Where pauses in foreground audio are insufficient to allow audio descriptions to convey the sense of the video, extended audio description is provided for all prerecorded video content in synchronized media.

 Understanding 1.2.7
 Hide techniques and failures for 1.2.7
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.2.7
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G8: Providing a movie with extended audio descriptions
SM1: Adding extended audio description in SMIL 1.0
SM2: Adding extended audio description in SMIL 2.0
Using any player that supports audio and video
 SHARE BACK TO TOP
1.2.8
Media Alternative (Prerecorded)
Level AAA
An alternative for time-based media is provided for all prerecorded synchronized media and for all prerecorded video-only media.

 Understanding 1.2.8
 Hide techniques and failures for 1.2.8
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.2.8
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Situation A: If the content is prerecorded synchronized media:
G69: Providing an alternative for time based media
G58: Placing a link to the alternative for time-based media immediately next to the non-text content
Linking to the alternative for time-based media using one of the following techniques
H53: Using the body of the object element
Situation B: If the content is prerecorded video-only:
G159: Providing an alternative for time-based media for video-only content
Failures for Success Criterion 1.2.8
F74: Failure of Success Criterion 1.2.2 and 1.2.8 due to not labeling a synchronized media alternative to text as an alternative
 SHARE BACK TO TOP
1.2.9
Audio-only (Live)
Level AAA
An alternative for time-based media that presents equivalent information for live audio-only content is provided.

 Understanding 1.2.9
 Hide techniques and failures for 1.2.9
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.2.9
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G151: Providing a link to a text transcript of a prepared statement or script if the script is followed
G150: Providing text based alternatives for live audio-only content
G157: Incorporating a live audio captioning service into a Web page
 SHARE BACK TO TOP
Guideline 1.3 – Adaptable
Create content that can be presented in different ways (for example simpler layout) without losing information or structure.
1.3.1
Info and Relationships
Level A
Information, structure, and relationships conveyed through presentation can be programmatically determined or are available in text.

 Understanding 1.3.1
 Hide techniques and failures for 1.3.1
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.3.1
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Situation A: The technology provides semantic structure to make information and relationships conveyed through presentation programmatically determinable:
ARIA11: Using ARIA landmarks to identify regions of a page
ARIA12: Using role=heading to identify headings
ARIA13: Using aria-labelledby to name regions and landmarks
ARIA16: Using aria-labelledby to provide a name for user interface controls
ARIA17: Using grouping roles to identify related form controls
ARIA20: Using the region role to identify a region of the page
G115: Using semantic elements to mark up structure AND H49: Using semantic markup to mark emphasized or special text
G117: Using text to convey information that is conveyed by variations in presentation of text
G140: Separating information and structure from presentation to enable different presentations
ARIA24: Semantically identifying a font icon with role="img"
Making information and relationships conveyed through presentation programmatically determinable using the following techniques:
G138: Using semantic markup whenever color cues are used
H51: Using table markup to present tabular information
H39: Using caption elements to associate data table captions with data tables
H73: Using the summary attribute of the table element to give an overview of data tables
H63: Using the scope attribute to associate header cells and data cells in data tables
H43: Using id and headers attributes to associate data cells with header cells in data tables
H44: Using label elements to associate text labels with form controls
H65: Using the title attribute to identify form controls when the label element cannot be used
H71: Providing a description for groups of form controls using fieldset and legend elements
H85: Using OPTGROUP to group OPTION elements inside a SELECT
H48: Using ol, ul and dl for lists or groups of links
H42: Using h1-h6 to identify headings
SCR21: Using functions of the Document Object Model (DOM) to add content to a page
H97: Grouping related links using the nav element
Situation B: The technology in use does NOT provide the semantic structure to make the information and relationships conveyed through presentation programmatically determinable:
G117: Using text to convey information that is conveyed by variations in presentation of text
Making information and relationships conveyed through presentation programmatically determinable or available in text using the following techniques:
T1: Using standard text formatting conventions for paragraphs
T2: Using standard text formatting conventions for lists
T3: Using standard text formatting conventions for headings
Failures for Success Criterion 1.3.1
F2: Failure of Success Criterion 1.3.1 due to using changes in text presentation to convey information without using the appropriate markup or text
F33: Failure of Success Criterion 1.3.1 and 1.3.2 due to using white space characters to create multiple columns in plain text content
F34: Failure of Success Criterion 1.3.1 and 1.3.2 due to using white space characters to format tables in plain text content
F42: Failure of Success Criteria 1.3.1, 2.1.1, 2.1.3, or 4.1.2 when emulating links
F43: Failure of Success Criterion 1.3.1 due to using structural markup in a way that does not represent relationships in the content
F46: Failure of Success Criterion 1.3.1 due to using th elements, layout tables
F48: Failure of Success Criterion 1.3.1 due to using the pre element to markup tabular information
F87: Failure of Success Criterion 1.3.1 due to inserting non-decorative content by using :before and :after pseudo-elements and the 'content' property in CSS
F90: Failure of Success Criterion 1.3.1 for incorrectly associating table headers and content via the headers and id attributes
F91: Failure of Success Criterion 1.3.1 for not correctly marking up table headers
F92: Failure of Success Criterion 1.3.1 due to the use of role presentation on content which conveys semantic information
 SHARE BACK TO TOP
1.3.2
Meaningful Sequence
Level A
When the sequence in which content is presented affects its meaning, a correct reading sequence can be programmatically determined.

 Understanding 1.3.2
 Hide techniques and failures for 1.3.2
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.3.2
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G57: Ordering the content in a meaningful sequence
Marking sequences in the content as meaningful AND G57: Ordering the content in a meaningful sequence
H34: Using a Unicode right-to-left mark (RLM) or left-to-right mark (LRM) to mix text direction inline
H56: Using the dir attribute on an inline element to resolve problems with nested directional runs
C6: Positioning content based on structural markup
C8: Using CSS letter-spacing to control spacing within a word
C27: Making the DOM order match the visual order
Failures for Success Criterion 1.3.2
F34: Failure of Success Criterion 1.3.1 and 1.3.2 due to using white space characters to format tables in plain text content
F33: Failure of Success Criterion 1.3.1 and 1.3.2 due to using white space characters to create multiple columns in plain text content
F32: Failure of Success Criterion 1.3.2 due to using white space characters to control spacing within a word
F49: Failure of Success Criterion 1.3.2 due to using an HTML layout table that does not make sense when linearized
F1: Failure of Success Criterion 1.3.2 due to changing the meaning of content by positioning information with CSS
 SHARE BACK TO TOP
1.3.3
Sensory Characteristics
Level A
Instructions provided for understanding and operating content do not rely solely on sensory characteristics of components such as shape, color, size, visual location, orientation, or sound.

Note 1: For requirements related to color, refer to Guideline 1.4.

 Understanding 1.3.3
 Hide techniques and failures for 1.3.3
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.3.3
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G96: Providing textual identification of items that otherwise rely only on sensory information to be understood
Failures for Success Criterion 1.3.3
F14: Failure of Success Criterion 1.3.3 due to identifying content only by its shape or location
F26: Failure of Success Criterion 1.3.3 due to using a graphical symbol alone to convey information
 SHARE BACK TO TOP
1.3.4
Orientation
Level AA
(Added in 2.1)
Content does not restrict its view and operation to a single display orientation, such as portrait or landscape, unless a specific display orientation is essential.

 Understanding 1.3.4
 Hide techniques and failures for 1.3.4
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.3.4
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Using CSS to set the orientation to allow both landscape and portrait.
Use of show/hide controls to allow access to content in different orientations.
Failures for Success Criterion 1.3.4
F97: Failure due to locking the orientation to landscape or portrait view
 SHARE BACK TO TOP
1.3.5
Identify Input Purpose
Level AA
(Added in 2.1)
The purpose of each input field collecting information about the user can be programmatically determined when:  Hide full description

The input field serves a purpose identified in the Input Purposes for User Interface Components section; and

The content is implemented using technologies with support for identifying the expected meaning for form input data.

 Understanding 1.3.5
 SHARE BACK TO TOP
1.3.6
Identify Purpose
Level AAA
(Added in 2.1)
In content implemented using markup languages, the purpose of User Interface Components, icons, and regions can be programmatically determined.

 Understanding 1.3.6
 Hide techniques and failures for 1.3.6
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.3.6
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

ARIA11: Using ARIA landmarks to identify regions of a page
Using microdata to markup user interface components (future link)
 SHARE BACK TO TOP
Guideline 1.4 – Distinguishable
Make it easier for users to see and hear content including separating foreground from background.
1.4.1
Use of Color
Level A
Color is not used as the only visual means of conveying information, indicating an action, prompting a response, or distinguishing a visual element.

Note 1: This success criterion addresses color perception specifically. Other forms of perception are covered in Guideline 1.3 including programmatic access to color and other visual presentation coding.

 Understanding 1.4.1
 Hide techniques and failures for 1.4.1
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.4.1
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Situation A: If the color of particular words, backgrounds, or other content is used to indicate information:
G14: Ensuring that information conveyed by color differences is also available in text
G205: Including a text cue for colored form control labels
G182: Ensuring that additional visual cues are available when text color differences are used to convey information
G183: Using a contrast ratio of 3:1 with surrounding text and providing additional visual cues on focus for links or controls where color alone is used to identify them
Situation B: If color is used within an image to convey information:
G111: Using color and pattern
G14: Ensuring that information conveyed by color differences is also available in text
Failures for Success Criterion 1.4.1
F13: Failure of Success Criterion 1.1.1 and 1.4.1 due to having a text alternative that does not include information that is conveyed by color differences in the image
F73: Failure of Success Criterion 1.4.1 due to creating links that are not visually evident without color vision
F81: Failure of Success Criterion 1.4.1 due to identifying required or error fields using color differences only
 SHARE BACK TO TOP
1.4.2
Audio Control
Level A
If any audio on a Web page plays automatically for more than 3 seconds, either a mechanism is available to pause or stop the audio, or a mechanism is available to control audio volume independently from the overall system volume level.

Note 1: Since any content that does not meet this success criterion can interfere with a user's ability to use the whole page, all content on the Web page (whether or not it is used to meet other success criteria) must meet this success criterion. See Conformance Requirement 5: Non-Interference.

 Understanding 1.4.2
 Hide techniques and failures for 1.4.2
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.4.2
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G60: Playing a sound that turns off automatically within three seconds
G170: Providing a control near the beginning of the Web page that turns off sounds that play automatically
G171: Playing sounds only on user request
Failures for Success Criterion 1.4.2
F23: Failure of 1.4.2 due to playing a sound longer than 3 seconds where there is no mechanism to turn it off
F93: Failure of Success Criterion 1.4.2 for absence of a way to pause or stop an HTML5 media element that autoplays
 SHARE BACK TO TOP
1.4.3
Contrast (Minimum)
Level AA
The visual presentation of text and images of text has a contrast ratio of at least 4.5:1, except for the following:  Hide full description

Large Text: Large-scale text and images of large-scale text have a contrast ratio of at least 3:1;

Incidental: Text or images of text that are part of an inactive user interface component, that are pure decoration, that are not visible to anyone, or that are part of a picture that contains significant other visual content, have no contrast requirement.

Logotypes: Text that is part of a logo or brand name has no contrast requirement.

 Understanding 1.4.3
 Hide techniques and failures for 1.4.3
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.4.3
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Situation A: text is less than 18 point if not bold and less than 14 point if bold
G18: Ensuring that a contrast ratio of at least 4.5:1 exists between text (and images of text) and background behind the text
G148: Not specifying background color, not specifying text color, and not using technology features that change those defaults
G174: Providing a control with a sufficient contrast ratio that allows users to switch to a presentation that uses sufficient contrast
Situation B: text is at least 18 point if not bold and at least 14 point if bold
G145: Ensuring that a contrast ratio of at least 3:1 exists between text (and images of text) and background behind the text
G148: Not specifying background color, not specifying text color, and not using technology features that change those defaults
G174: Providing a control with a sufficient contrast ratio that allows users to switch to a presentation that uses sufficient contrast
Failures for Success Criterion 1.4.3
F24: Failure of Success Criterion 1.4.3, 1.4.6 and 1.4.8 due to specifying foreground colors without specifying background colors or vice versa
F83: Failure of Success Criterion 1.4.3 and 1.4.6 due to using background images that do not provide sufficient contrast with foreground text (or images of text)
 SHARE BACK TO TOP
1.4.4
Resize text
Level AA
Except for captions and images of text, text can be resized without assistive technology up to 200 percent without loss of content or functionality.

 Understanding 1.4.4
 Hide techniques and failures for 1.4.4
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.4.4
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G142: Using a technology that has commonly-available user agents that support zoom
Ensuring that text containers resize when the text resizes AND using measurements that are relative to other measurements in the content by using one or more of the following techniques:
C28: Specifying the size of text containers using em units
Techniques for relative measurements
C12: Using percent for font sizes
C13: Using named font sizes
C14: Using em units for font sizes
Techniques for text container resizing
SCR34: Calculating size and position in a way that scales with text size
G146: Using liquid layout
G178: Providing controls on the Web page that allow users to incrementally change the size of all text on the page up to 200 percent
G179: Ensuring that there is no loss of content or functionality when the text resizes and text containers do not change their width
Failures for Success Criterion 1.4.4
F69: Failure of Success Criterion 1.4.4 when resizing visually rendered text up to 200 percent causes the text, image or controls to be clipped, truncated or obscured
F80: Failure of Success Criterion 1.4.4 when text-based form controls do not resize when visually rendered text is resized up to 200%
F94: Failure of Success Criterion 1.4.4 due to text sized in viewport units
[ SHARE](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#captions-live)[ BACK TO TOP](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#top)
1.4.5
Images of Text
Level AA
If the technologies being used can achieve the visual presentation, text is used to convey information rather than images of text except for the following:  Hide full description

Customizable: The image of text can be visually customized to the user's requirements;

Essential: A particular presentation of text is essential to the information being conveyed.

Note 1: Logotypes (text that is part of a logo or brand name) are considered essential.

 Understanding 1.4.5
 Hide techniques and failures for 1.4.5
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.4.5
Note: Other techniques may also be sufficient if they meet the success criterion. See [Understanding Techniques.](https://www.w3.org/TR/2014/NOTE-UNDERSTANDING-WCAG20-20140916/understanding-techniques.html#understanding-techniques)

C22: Using CSS to control visual presentation of text
C30: Using CSS to replace text with images of text and providing user interface controls to switch
G140: Separating information and structure from presentation to enable different presentations
 SHARE BACK TO TOP
1.4.6
Contrast (Enhanced)
Level AAA
The visual presentation of text and images of text has a contrast ratio of at least 7:1, except for the following:  Hide full description

Large Text: Large-scale text and images of large-scale text have a contrast ratio of at least 4.5:1;

Incidental: Text or images of text that are part of an inactive user interface component, that are pure decoration, that are not visible to anyone, or that are part of a picture that contains significant other visual content, have no contrast requirement.

Logotypes: Text that is part of a logo or brand name has no contrast requirement.

 Understanding 1.4.6
 Hide techniques and failures for 1.4.6
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.4.6
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Situation A: text is less than 18 point if not bold and less than 14 point if bold
G17: Ensuring that a contrast ratio of at least 7:1 exists between text (and images of text) and background behind the text
G148: Not specifying background color, not specifying text color, and not using technology features that change those defaults
G174: Providing a control with a sufficient contrast ratio that allows users to switch to a presentation that uses sufficient contrast
Situation B: text is as least 18 point if not bold and at least 14 point if bold
G18: Ensuring that a contrast ratio of at least 4.5:1 exists between text (and images of text) and background behind the text
G148: Not specifying background color, not specifying text color, and not using technology features that change those defaults
G174: Providing a control with a sufficient contrast ratio that allows users to switch to a presentation that uses sufficient contrast
Failures for Success Criterion 1.4.6
F24: Failure of Success Criterion 1.4.3, 1.4.6 and 1.4.8 due to specifying foreground colors without specifying background colors or vice versa
F83: Failure of Success Criterion 1.4.3 and 1.4.6 due to using background images that do not provide sufficient contrast with foreground text (or images of text)
 SHARE BACK TO TOP
1.4.7
Low or No Background Audio
Level AAA
For prerecorded audio-only content that (1) contains primarily speech in the foreground, (2) is not an audio CAPTCHA or audio logo, and (3) is not vocalization intended to be primarily musical expression such as singing or rapping, at least one of the following is true:  Hide full description

No Background: The audio does not contain background sounds.

Turn Off: The background sounds can be turned off.

20 dB: The background sounds are at least 20 decibels lower than the foreground speech content, with the exception of occasional sounds that last for only one or two seconds. Per the definition of "decibel," background sound that meets this requirement will be approximately four times quieter than the foreground speech content.

 Understanding 1.4.7
 Hide techniques and failures for 1.4.7
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.4.7
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G56: Mixing audio files so that non-speech sounds are at least 20 decibels lower than the speech audio content
 SHARE BACK TO TOP
1.4.8
Visual Presentation
Level AAA
For the visual presentation of blocks of text, a mechanism is available to achieve the following:  Hide full description

Foreground and background colors can be selected by the user.

Width is no more than 80 characters or glyphs (40 if CJK).

Text is not justified (aligned to both the left and the right margins).

Line spacing (leading) is at least space-and-a-half within paragraphs, and paragraph spacing is at least 1.5 times larger than the line spacing.

Text can be resized without assistive technology up to 200 percent in a way that does not require the user to scroll horizontally to read a line of text on a full-screen window.

 Understanding 1.4.8
 Hide techniques and failures for 1.4.8
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.4.8
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

First Requirement: Techniques to ensure foreground and background colors can be selected by the user
C23: Specifying text and background colors of secondary content such as banners, features and navigation in CSS while not specifying text and background colors of the main content OR
C25: Specifying borders and layout in CSS to delineate areas of a Web page while not specifying text and text-background colors OR
G156: Using a technology that has commonly-available user agents that can change the foreground and background of blocks of text OR
G148: Not specifying background color, not specifying text color, and not using technology features that change those defaults OR
G175: Providing a multi color selection tool on the page for foreground and background colors OR
Second Requirement: Techniques to ensure width is no more than 80 characters or glyphs (40 if CJK)
G204: Not interfering with the user agent's reflow of text as the viewing window is narrowed OR
C20: Using relative measurements to set column widths so that lines can average 80 characters or less when the browser is resized
Third Requirement: Techniques to ensure text is not justified (aligned to both the left and the right margins)
C19: Specifying alignment either to the left OR right in CSS OR
G172: Providing a mechanism to remove full justification of text OR
G169: Aligning text on only one side
Fourth Requirement: Techniques to ensure line spacing (leading) is at least space-and-a-half within paragraphs, and paragraph spacing is at least 1.5 times larger than the line spacing
G188: Providing a button on the page to increase line spaces and paragraph spaces OR
C21: Specifying line spacing in CSS
Fifth Requirement: Techniques to ensure text can be resized without assistive technology up to 200 percent in a way that does not require the user to scroll horizontally to read a line of text on a full-screen window
Not interfering with the user agent's reflow of text as the viewing window is narrowed
G146: Using liquid layout AND using measurements that are relative to other measurements in the content by
C12: Using percent for font sizes OR
C13: Using named font sizes OR
C14: Using em units for font sizes OR
C24: Using percentage values in CSS for container sizes OR
SCR34: Calculating size and position in a way that scales with text size
G206: Providing options within the content to switch to a layout that does not require the user to scroll horizontally to read a line of text
Failures for Success Criterion 1.4.8
F24: Failure of Success Criterion 1.4.3, 1.4.6 and 1.4.8 due to specifying foreground colors without specifying background colors or vice versa
F88: Failure of Success Criterion 1.4.8 due to using text that is justified (aligned to both the left and the right margins)
[ SHARE](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#audio-description-prerecorded)[ BACK TO TOP](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#top)
1.4.9
Images of Text (No Exception)
Level AAA
Images of text are only used for pure decoration or where a particular presentation of text is essential to the information being conveyed.

Note 1: Logotypes (text that is part of a logo or brand name) are considered essential.

 Understanding 1.4.9
 Hide techniques and failures for 1.4.9
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.4.9
Note: Other techniques may also be sufficient if they meet the success criterion. See [Understanding Techniques.](https://www.w3.org/TR/2014/NOTE-UNDERSTANDING-WCAG20-20140916/understanding-techniques.html#understanding-techniques)

C22: Using CSS to control visual presentation of text
C30: Using CSS to replace text with images of text and providing user interface controls to switch
G140: Separating information and structure from presentation to enable different presentations
[ SHARE](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#sign-language-prerecorded)[ BACK TO TOP](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#top)
1.4.10
Reflow
Level AA
(Added in 2.1)
Content can be presented without loss of information or functionality, and without requiring scrolling in two dimensions for:  Hide full description

Vertical scrolling content at a width equivalent to 320 CSS pixels;

Horizontal scrolling content at a height equivalent to 256 CSS pixels;

Except for parts of the content which require two-dimensional layout for usage or meaning.

 Understanding 1.4.10
 Hide techniques and failures for 1.4.10
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.4.10
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

C32: Using media queries and grid CSS to reflow columns
C31: Using CSS Flexbox to reflow content
C33: Allowing for Reflow with Long URLs and Strings of Text
C38: Using CSS width, max-width and flexbox to fit labels and inputs
SCR34: Calculating size and position in a way that scales with text size
G206: Providing options within the content to switch to a layout that does not require the user to scroll horizontally to read a line of text
@@ New: Using PDF/UA when creating PDFs.
Failures for Success Criterion 1.4.10
@@ Using fixed sized containers and fixed position content (CSS)
@@ (HTML) Using preformatted text or excluding preformatting text as an exception to no two dimensional scrolling.
 SHARE BACK TO TOP
1.4.11
Non-text Contrast
Level AA
(Added in 2.1)
The visual presentation of the following have a contrast ratio of at least 3:1 against adjacent color(s):  Hide full description

User Interface Components: Visual information required to identify user interface components and states, except for inactive components or where the appearance of the component is determined by the user agent and not modified by the author;

Graphical Objects: Parts of graphics required to understand the content, except when a particular presentation of graphics is essential to the information being conveyed.

 Understanding 1.4.11
 Hide techniques and failures for 1.4.11
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.4.11
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

User Interface Component contrast
G195: Using an author-supplied, highly visible focus indicator
Graphics with sufficient contrast
G207: Ensuring that a contrast ratio of 3:1 is provided for icons
G209: Provide sufficient contrast at the boundaries between adjoining colors
Text in or over graphics
@@ Include labels and values with the graphic (TBD)
G18: Ensuring that a contrast ratio of at least 4.5:1 exists between text (and images of text) and background behind the text
G145: Ensuring that a contrast ratio of at least 3:1 exists between text (and images of text) and background behind the text
G174: Providing a control with a sufficient contrast ratio that allows users to switch to a presentation that uses sufficient contrast
Failures for Success Criterion 1.4.11
F78: Failure of Success Criterion 2.4.7 due to styling element outlines and borders in a way that removes or renders non-visible the visual focus indicator
 SHARE BACK TO TOP
1.4.12
Text Spacing
Level AA
(Added in 2.1)
In content implemented using markup languages that support the following text style properties, no loss of content or functionality occurs by setting all of the following and by changing no other style property:  Hide full description

Line height (line spacing) to at least 1.5 times the font size;

Spacing following paragraphs to at least 2 times the font size;

Letter spacing (tracking) to at least 0.12 times the font size;

Word spacing to at least 0.16 times the font size.

Exception: Human languages and scripts that do not make use of one or more of these text style properties in written text can conform using only the properties that exist for that combination of language and script.

 Understanding 1.4.12
 Hide techniques and failures for 1.4.12
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.4.12
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

C36: Allowing for text spacing override
C35: Allowing for text spacing without wrapping
Failures for Success Criterion 1.4.12
Failure of Success Criterion 1.4.12 due to not allowing for spacing override. (Future technique)
 SHARE BACK TO TOP
1.4.13
Content on Hover or Focus
Level AA
(Added in 2.1)
Where receiving and then removing pointer hover or keyboard focus triggers additional content to become visible and then hidden, the following are true:  Hide full description

Dismissible: A mechanism is available to dismiss the additional content without moving pointer hover or keyboard focus, unless the additional content communicates an input error or does not obscure or replace other content;

Hoverable: If pointer hover can trigger the additional content, then the pointer can be moved over the additional content without the additional content disappearing;

Persistent: The additional content remains visible until the hover or focus trigger is removed, the user dismisses it, or its information is no longer valid.

Exception: The visual presentation of the additional content is controlled by the user agent and is not modified by the author.

 Understanding 1.4.13
 Hide techniques and failures for 1.4.13
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 1.4.13
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

@@ ARIA: Using role="tooltip"
@@ CSS: Using hover and focus pseudo classes
Failures for Success Criterion 1.4.13
F95: Failure of Success Criterion 1.4.13 due to content shown on hover not being hoverable
@@ Failure to make content dismissable without moving pointer hover or keyboard focus
@@ Failure to meet by content on hover or focus not remaining visible until dismissed or invalid
 SHARE BACK TO TOP
Principle 2 – Operable
User interface components and navigation must be operable.

Guideline 2.1 – Keyboard Accessible
Make all functionality available from a keyboard.
2.1.1
Keyboard
Level A
All functionality of the content is operable through a keyboard interface without requiring specific timings for individual keystrokes, except where the underlying function requires input that depends on the path of the user's movement and not just the endpoints.

Note 1: This exception relates to the underlying function, not the input technique. For example, if using handwriting to enter text, the input technique (handwriting) requires path-dependent input but the underlying function (text input) does not.

Note 2: This does not forbid and should not discourage providing mouse input or other input methods in addition to keyboard operation.

 Understanding 2.1.1
 Hide techniques and failures for 2.1.1
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.1.1
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G202: Ensuring keyboard control for all functionality
Ensuring keyboard control by using one of the following techniques.
H91: Using HTML form controls and links
G90: Providing keyboard-triggered event handlers
SCR20: Using both keyboard and other device-specific functions
SCR35: Making actions keyboard accessible by using the onclick event of anchors and buttons
SCR2: Using redundant keyboard and mouse event handlers
Failures for Success Criterion 2.1.1
F54: Failure of Success Criterion 2.1.1 due to using only pointing-device-specific event handlers (including gesture) for a function
F55: Failure of Success Criteria 2.1.1, 2.4.7, and 3.2.1 due to using script to remove focus when focus is received
F42: Failure of Success Criteria 1.3.1, 2.1.1, 2.1.3, or 4.1.2 when emulating links
 SHARE BACK TO TOP
2.1.2
No Keyboard Trap
Level A
If keyboard focus can be moved to a component of the page using a keyboard interface, then focus can be moved away from that component using only a keyboard interface, and, if it requires more than unmodified arrow or tab keys or other standard exit methods, the user is advised of the method for moving focus away.

Note 1: Since any content that does not meet this success criterion can interfere with a user's ability to use the whole page, all content on the Web page (whether it is used to meet other success criteria or not) must meet this success criterion. See Conformance Requirement 5: Non-Interference.

 Understanding 2.1.2
 Hide techniques and failures for 2.1.2
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.1.2
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G21: Ensuring that users are not trapped in content
Failures for Success Criterion 2.1.2
F10: Failure of Success Criterion 2.1.2 and Conformance Requirement 5 due to combining multiple content formats in a way that traps users inside one format type
 SHARE BACK TO TOP
2.1.3
Keyboard (No Exception)
Level AAA
All functionality of the content is operable through a keyboard interface without requiring specific timings for individual keystrokes.

 Understanding 2.1.3
 SHARE BACK TO TOP
2.1.4
Character Key Shortcuts
Level A
(Added in 2.1)
If a keyboard shortcut is implemented in content using only letter (including upper- and lower-case letters), punctuation, number, or symbol characters, then at least one of the following is true:  Hide full description

Turn off: A mechanism is available to turn the shortcut off;

Remap: A mechanism is available to remap the shortcut to include one or more non-printable keyboard keys (e.g., Ctrl, Alt);

Active only on focus: The keyboard shortcut for a user interface component is only active when that component has focus.

 Understanding 2.1.4
 Hide techniques and failures for 2.1.4
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.1.4
Note: Other techniques may also be sufficient if they meet the success criterion. See [Understanding Techniques.](https://www.w3.org/TR/2014/NOTE-UNDERSTANDING-WCAG20-20140916/understanding-techniques.html#understanding-techniques)

Users have a way to turn off single-key shortcuts.
A mechanism is provided to allow users to change character-key shortcuts. The remapping mechanism includes non-printing characters. The alternative shortcuts could be longer strings of up to 25 characters that would directly serve as native speech commands for any speech engine.
Failures for Success Criterion 2.1.4
Failure of Success Criteria 2.1.4 due to a webpage or web app that includes single-key shortcuts not including a control that allows users to turn the shortcuts off or a control that allows users to change the shortcuts to key combinations that include keys that are not upper or lower-case letters, punctuation, number, or symbol characters.
[ SHARE](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#extended-audio-description-prerecorded)[ BACK TO TOP](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#top)
Guideline 2.2 – Enough Time
Provide users enough time to read and use content.
2.2.1
Timing Adjustable
Level A
For each time limit that is set by the content, at least one of the following is true:  Hide full description

Turn off: The user is allowed to turn off the time limit before encountering it; or

Adjust: The user is allowed to adjust the time limit before encountering it over a wide range that is at least ten times the length of the default setting; or

Extend: The user is warned before time expires and given at least 20 seconds to extend the time limit with a simple action (for example, "press the space bar"), and the user is allowed to extend the time limit at least ten times; or

Real-time Exception: The time limit is a required part of a real-time event (for example, an auction), and no alternative to the time limit is possible; or

Essential Exception: The time limit is essential and extending it would invalidate the activity; or

20 Hour Exception: The time limit is longer than 20 hours.

 Understanding 2.2.1
 Hide techniques and failures for 2.2.1
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.2.1
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Situation A: If there are session time limits:
G133: Providing a checkbox on the first page of a multipart form that allows users to ask for longer session time limit or no session time limit
G198: Providing a way for the user to turn the time limit off
Situation B: If a time limit is controlled by a script on the page:
G198: Providing a way for the user to turn the time limit off
G180: Providing the user with a means to set the time limit to 10 times the default time limit
SCR16: Providing a script that warns the user a time limit is about to expire AND SCR1: Allowing the user to extend the default time limit
Situation C: If there are time limits on reading:
G4: Allowing the content to be paused and restarted from where it was paused
G198: Providing a way for the user to turn the time limit off
SCR33: Using script to scroll content, and providing a mechanism to pause it
SCR36: Providing a mechanism to allow users to display moving, scrolling, or auto-updating text in a static window or area
Failures for Success Criterion 2.2.1
F40: Failure of Success Criterion 2.2.1 and 2.2.4 due to using meta redirect with a time limit
F41: Failure of Success Criterion 2.2.1, 2.2.4, and 3.2.5 due to using meta refresh to reload the page
F58: Failure of Success Criterion 2.2.1 due to using server-side techniques to automatically redirect pages after a time-out
 SHARE BACK TO TOP
2.2.2
Pause, Stop, Hide
Level A
For moving, blinking, scrolling, or auto-updating information, all of the following are true:  Hide full description

Moving, blinking, scrolling: For any moving, blinking or scrolling information that (1) starts automatically, (2) lasts more than five seconds, and (3) is presented in parallel with other content, there is a mechanism for the user to pause, stop, or hide it unless the movement, blinking, or scrolling is part of an activity where it is essential; and

Auto-updating: For any auto-updating information that (1) starts automatically and (2) is presented in parallel with other content, there is a mechanism for the user to pause, stop, or hide it or to control the frequency of the update unless the auto-updating is part of an activity where it is essential.

Note 1: For requirements related to flickering or flashing content, refer to Guideline 2.3.

Note 2: Since any content that does not meet this success criterion can interfere with a user's ability to use the whole page, all content on the Web page (whether it is used to meet other success criteria or not) must meet this success criterion. See Conformance Requirement 5: Non-Interference.

Note 3: Content that is updated periodically by software or that is streamed to the user agent is not required to preserve or present information that is generated or received between the initiation of the pause and resuming presentation, as this may not be technically possible, and in many situations could be misleading to do so.

Note 4: An animation that occurs as part of a preload phase or similar situation can be considered essential if interaction cannot occur during that phase for all users and if not indicating progress could confuse users or cause them to think that content was frozen or broken.

 Understanding 2.2.2
 Hide techniques and failures for 2.2.2
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.2.2
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G4: Allowing the content to be paused and restarted from where it was paused
SCR33: Using script to scroll content, and providing a mechanism to pause it
G11: Creating content that blinks for less than 5 seconds
G187: Using a technology to include blinking content that can be turned off via the user agent
G152: Setting animated gif images to stop blinking after n cycles (within 5 seconds)
SCR22: Using scripts to control blinking and stop it in five seconds or less
G186: Using a control in the Web page that stops moving, blinking, or auto-updating content
G191: Providing a link, button, or other mechanism that reloads the page without any blinking content
Failures for Success Criterion 2.2.2
F16: Failure of Success Criterion 2.2.2 due to including scrolling content where movement is not essential to the activity without also including a mechanism to pause and restart the content
F47: Failure of Success Criterion 2.2.2 due to using the blink element
F4: Failure of Success Criterion 2.2.2 due to using text-decoration:blink without a mechanism to stop it in less than five seconds
F50: Failure of Success Criterion 2.2.2 due to a script that causes a blink effect without a mechanism to stop the blinking at 5 seconds or less
F7: Failure of Success Criterion 2.2.2 due to an object or applet, such as Java or Flash, for more than five seconds
 SHARE BACK TO TOP
2.2.3
No Timing
Level AAA
Timing is not an essential part of the event or activity presented by the content, except for non-interactive synchronized media and real-time events.

 Understanding 2.2.3
 Hide techniques and failures for 2.2.3
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.2.3
Note: Other techniques may also be sufficient if they meet the success criterion. See [Understanding Techniques.](https://www.w3.org/TR/2014/NOTE-UNDERSTANDING-WCAG20-20140916/understanding-techniques.html#understanding-techniques)

G5: Allowing users to complete an activity without any time limit
 SHARE BACK TO TOP
2.2.4
Interruptions
Level AAA
Interruptions can be postponed or suppressed by the user, except interruptions involving an emergency.

 Understanding 2.2.4
 Hide techniques and failures for 2.2.4
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.2.4
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G75: Providing a mechanism to postpone any updating of content
G76: Providing a mechanism to request an update of the content instead of updating automatically
SCR14: Using scripts to make nonessential alerts optional
Failures for Success Criterion 2.2.4
F40: Failure of Success Criterion 2.2.1 and 2.2.4 due to using meta redirect with a time limit
F41: Failure of Success Criterion 2.2.1, 2.2.4, and 3.2.5 due to using meta refresh to reload the page
[ SHARE](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#media-alternative-prerecorded)[ BACK TO TOP](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#top)
2.2.5
Re-authenticating
Level AAA
When an authenticated session expires, the user can continue the activity without loss of data after re-authenticating.

 Understanding 2.2.5
 Hide techniques and failures for 2.2.5
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.2.5
Note: Other techniques may also be sufficient if they meet the success criterion. See [Understanding Techniques.](https://www.w3.org/TR/2014/NOTE-UNDERSTANDING-WCAG20-20140916/understanding-techniques.html#understanding-techniques)

Providing options to continue without loss of data using one of the following techniques:
G105: Saving data so that it can be used after a user re-authenticates
G181: Encoding user data as hidden or encrypted data in a re-authorization page
Failures for Success Criterion 2.2.5
F12: Failure of Success Criterion 2.2.5 due to having a session time limit without a mechanism re-authentication
[ SHARE](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#audio-only-live)[ BACK TO TOP](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#top)
2.2.6
Timeouts
Level AAA
(Added in 2.1)
Users are warned of the duration of any user inactivity that could cause data loss, unless the data is preserved for more than 20 hours when the user does not take any actions.

 Understanding 2.2.6
 Hide techniques and failures for 2.2.6
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.2.6
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Setting a session timeout to occur following at least 20 hours of inactivity.
Store user data for more than 20 hours.
Provide a warning of the duration of user inactivity at the start of a process.
 SHARE BACK TO TOP
Guideline 2.3 – Seizures and Physical Reactions
Do not design content in a way that is known to cause seizures or physical reactions.
2.3.1
Three Flashes or Below Threshold
Level A
Web pages do not contain anything that flashes more than three times in any one second period, or the flash is below the general flash and red flash thresholds.

Note 1: Since any content that does not meet this success criterion can interfere with a user's ability to use the whole page, all content on the Web page (whether it is used to meet other success criteria or not) must meet this success criterion. See Conformance Requirement 5: Non-Interference.

 Understanding 2.3.1
 Hide techniques and failures for 2.3.1
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.3.1
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G19: Ensuring that no component of the content flashes more than three times in any 1-second period
G176: Keeping the flashing area small enough
G15: Using a tool to ensure that content does not violate the general flash threshold or red flash threshold
 SHARE BACK TO TOP
2.3.2
Three Flashes
Level AAA
Web pages do not contain anything that flashes more than three times in any one second period.

 Understanding 2.3.2
 Hide techniques and failures for 2.3.2
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.3.2
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G19: Ensuring that no component of the content flashes more than three times in any 1-second period
 SHARE BACK TO TOP
2.3.3
Animation from Interactions
Level AAA
(Added in 2.1)
Motion animation triggered by interaction can be disabled, unless the animation is essential to the functionality or the information being conveyed.

 Understanding 2.3.3
 Hide techniques and failures for 2.3.3
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.3.3
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

C39: Using the CSS reduce-motion query to prevent motion
Gx: Allowing users to set a preference that prevents animation.
 SHARE BACK TO TOP
Guideline 2.4 – Navigable
Provide ways to help users navigate, find content, and determine where they are.
2.4.1
Bypass Blocks
Level A
A mechanism is available to bypass blocks of content that are repeated on multiple Web pages.

 Understanding 2.4.1
 Hide techniques and failures for 2.4.1
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.4.1
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Creating links to skip blocks of repeated material using one of the following techniques:
G1: Adding a link at the top of each page that goes directly to the main content area
G123: Adding a link at the beginning of a block of repeated content to go to the end of the block
G124: Adding links at the top of the page to each area of the content
Grouping blocks of repeated material in a way that can be skipped, using one of the following techniques:
ARIA11: Using ARIA landmarks to identify regions of a page
H69: Providing heading elements at the beginning of each section of content
H70: Using frame elements to group blocks of repeated material AND H64: Using the title attribute of the frame and iframe elements
SCR28: Using an expandable and collapsible menu to bypass block of content
 SHARE BACK TO TOP
2.4.2
Page Titled
Level A
Web pages have titles that describe topic or purpose.

 Understanding 2.4.2
 Hide techniques and failures for 2.4.2
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.4.2
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G88: Providing descriptive titles for Web pages
H25: Providing a title using the title element
Failures for Success Criterion 2.4.2
F25: Failure of Success Criterion 2.4.2 due to the title of a Web page not identifying the contents
 SHARE BACK TO TOP
2.4.3
Focus Order
Level A
If a Web page can be navigated sequentially and the navigation sequences affect meaning or operation, focusable components receive focus in an order that preserves meaning and operability.

 Understanding 2.4.3
 Hide techniques and failures for 2.4.3
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.4.3
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G59: Placing the interactive elements in an order that follows sequences and relationships within the content
Giving focus to elements in an order that follows sequences and relationships within the content using one of the following techniques:
H4: Creating a logical tab order through links, form controls, and objects
C27: Making the DOM order match the visual order
Changing a Web page dynamically using one of the following techniques:
SCR26: Inserting dynamic content into the Document Object Model immediately following its trigger element
SCR37: Creating Custom Dialogs in a Device Independent Way
SCR27: Reordering page sections using the Document Object Model
Failures for Success Criterion 2.4.3
F44: Failure of Success Criterion 2.4.3 due to using tabindex to create a tab order that does not preserve meaning and operability
F85: Failure of Success Criterion 2.4.3 due to using dialogs or menus that are not adjacent to their trigger control in the sequential navigation order
 SHARE BACK TO TOP
2.4.4
Link Purpose (In Context)
Level A
The purpose of each link can be determined from the link text alone or from the link text together with its programmatically determined link context, except where the purpose of the link would be ambiguous to users in general.

 Understanding 2.4.4
 Hide techniques and failures for 2.4.4
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.4.4
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G91: Providing link text that describes the purpose of a link
H30: Providing link text that describes the purpose of a link for anchor elements
H24: Providing text alternatives for the area elements of image maps
Allowing the user to choose short or long link text using one of the techniques below:
G189: Providing a control near the beginning of the Web page that changes the link text
SCR30: Using scripts to change the link text
G53: Identifying the purpose of a link using link text combined with the text of the enclosing sentence
Providing a supplemental description of the purpose of a link using one of the following techniques:
H33: Supplementing link text with the title attribute
C7: Using CSS to hide a portion of the link text
Identifying the purpose of a link using link text combined with programmatically determined link context using one of the following techniques:
ARIA7: Using aria-labelledby for link purpose
ARIA8: Using aria-label for link purpose
H77: Identifying the purpose of a link using link text combined with its enclosing list item
H78: Identifying the purpose of a link using link text combined with its enclosing paragraph
H79: Identifying the purpose of a link in a data table using the link text combined with its enclosing table cell and associated table header cells
H81: Identifying the purpose of a link in a nested list using link text combined with the parent list item under which the list is nested
G91: Providing link text that describes the purpose of a link
Failures for Success Criterion 2.4.4
F63: Failure of Success Criterion 2.4.4 due to providing link context only in content that is not related to the link
F89: Failure of Success Criteria 2.4.4, 2.4.9 and 4.1.2 due to not providing an accessible name for an image which is the only content in a link
 SHARE BACK TO TOP
2.4.5
Multiple Ways
Level AA
More than one way is available to locate a Web page within a set of Web pages except where the Web Page is the result of, or a step in, a process.

 Understanding 2.4.5
 Hide techniques and failures for 2.4.5
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.4.5
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Using two or more of the following techniques:
G125: Providing links to navigate to related Web pages
G64: Providing a Table of Contents
G63: Providing a site map
G161: Providing a search function to help users find content
G126: Providing a list of links to all other Web pages
G185: Linking to all of the pages on the site from the home page
 SHARE BACK TO TOP
2.4.6
Headings and Labels
Level AA
Headings and labels describe topic or purpose.

 Understanding 2.4.6
 Hide techniques and failures for 2.4.6
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.4.6
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G130: Providing descriptive headings
G131: Providing descriptive labels
 SHARE BACK TO TOP
2.4.7
Focus Visible
Level AA
Any keyboard operable user interface has a mode of operation where the keyboard focus indicator is visible.

 Understanding 2.4.7
 Hide techniques and failures for 2.4.7
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.4.7
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G149: Using user interface components that are highlighted by the user agent when they receive focus
C15: Using CSS to change the presentation of a user interface component when it receives focus
G165: Using the default focus indicator for the platform so that high visibility default focus indicators will carry over
G195: Using an author-supplied, highly visible focus indicator
@@@ Using a change of contrast ratio to provide a visible focus indicator
SCR31: Using script to change the background color or border of the element with focus
Failures for Success Criterion 2.4.7
F55: Failure of Success Criteria 2.1.1, 2.4.7, and 3.2.1 due to using script to remove focus when focus is received
F78: Failure of Success Criterion 2.4.7 due to styling element outlines and borders in a way that removes or renders non-visible the visual focus indicator
 SHARE BACK TO TOP
2.4.8
Location
Level AAA
Information about the user's location within a set of Web pages is available.

 Understanding 2.4.8
 Hide techniques and failures for 2.4.8
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.4.8
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G65: Providing a breadcrumb trail
G63: Providing a site map
G128: Indicating current location within navigation bars
G127: Identifying a Web page's relationship to a larger collection of Web pages
H59: Using the link element and navigation tools
 SHARE BACK TO TOP
2.4.9
Link Purpose (Link Only)
Level AAA
A mechanism is available to allow the purpose of each link to be identified from link text alone, except where the purpose of the link would be ambiguous to users in general.

 Understanding 2.4.9
 Hide techniques and failures for 2.4.9
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.4.9
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

ARIA8: Using aria-label for link purpose
G91: Providing link text that describes the purpose of a link
H30: Providing link text that describes the purpose of a link for anchor elements
H24: Providing text alternatives for the area elements of image maps
Allowing the user to choose short or long link text using one of the techniques below:
G189: Providing a control near the beginning of the Web page that changes the link text
SCR30: Using scripts to change the link text
Providing a supplemental description of the purpose of a link using one of the following techniques:
C7: Using CSS to hide a portion of the link text
Semantically indicating links using one of the following techniques:
Failures for Success Criterion 2.4.9
F84: Failure of Success Criterion 2.4.9 due to using a non-specific link such as "click here" or "more" without a mechanism to change the link text to specific text.
F89: Failure of Success Criteria 2.4.4, 2.4.9 and 4.1.2 due to not providing an accessible name for an image which is the only content in a link
 SHARE BACK TO TOP
2.4.10
Section Headings
Level AAA
Section headings are used to organize the content.

Note 1: "Heading" is used in its general sense and includes titles and other ways to add a heading to different types of content.

Note 2: This success criterion covers sections within writing, not user interface components. User Interface components are covered under Success Criterion 4.1.2.

 Understanding 2.4.10
 Hide techniques and failures for 2.4.10
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.4.10
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G141: Organizing a page using headings
H69: Providing heading elements at the beginning of each section of content
 SHARE BACK TO TOP
Guideline 2.5 – Input Modalities
Make it easier for users to operate functionality through various inputs beyond keyboard.
2.5.1
Pointer Gestures
Level A
(Added in 2.1)
All functionality that uses multipoint or path-based gestures for operation can be operated with a single pointer without a path-based gesture, unless a multipoint or path-based gesture is essential.

 Understanding 2.5.1
 Hide techniques and failures for 2.5.1
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.5.1
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

GXXX: Do not rely on path-based gestures
GXXX: Do not rely on multipoint gestures
GXXX: Provide controls that do not require complex gestures and perform the same function as complex gestures
GXXX: Single-point activation for spatial positioning and manipulation
Failures for Success Criterion 2.5.1
Functionality can be operated by pointer input but not with single-point activation alone
 SHARE BACK TO TOP
2.5.2
Pointer Cancellation
Level A
(Added in 2.1)
For functionality that can be operated using a single pointer, at least one of the following is true:  Hide full description

No Down-Event: The down-event of the pointer is not used to execute any part of the function;

Abort or Undo: Completion of the function is on the up-event, and a mechanism is available to abort the function before completion or to undo the function after completion;

Up Reversal: The up-event reverses any outcome of the preceding down-event;

Essential: Completing the function on the down-event is essential.

 Understanding 2.5.2
 Hide techniques and failures for 2.5.2
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.5.2
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G210: Ensuring that drag-and-drop actions can be cancelled
G211: Matching the accessible name to the visible label
@@ Touch events are only triggered when touch is removed from a control.
Failures for Success Criterion 2.5.2
@@ Failure of SC 2.5.3 due to activating a button on initial touch location rather than the final touch location.
 SHARE BACK TO TOP
2.5.3
Label in Name
Level A
(Added in 2.1)
For user interface components with labels that include text or images of text, the name contains the text that is presented visually.

 Understanding 2.5.3
 Hide techniques and failures for 2.5.3
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.5.3
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G208: Including the text of the visible label as part of the accessible name
G211: Matching the accessible name to the visible label
Failures for Success Criterion 2.5.3
F96: Failure due to the accessible name not containing the visible label text
@@ Accessible name contains the visible label text, but the words of the visible label are not in the same order as they are in the visible label text
@@ Accessible name contains the visible label text, but one or more other words are interspersed in the label
 SHARE BACK TO TOP
2.5.4
Motion Actuation
Level A
(Added in 2.1)
Functionality that can be operated by device motion or user motion can also be operated by user interface components and responding to the motion can be disabled to prevent accidental actuation, except when:  Hide full description

Supported Interface: The motion is used to operate functionality through an accessibility supported interface;

Essential: The motion is essential for the function and doing so would invalidate the activity.

 Understanding 2.5.4
 Hide techniques and failures for 2.5.4
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.5.4
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G213: Provide conventional controls and an application setting for motion activated input
GXXX: Supporting system level features which allow the user to disable motion actuation
Failures for Success Criterion 2.5.4
FXXX: Failure of Success Criterion 2.5.4 due to functionality that can only be activated via devicemotion events (e.g., shaking or tilting)
FXXX: Failure of Success Criterion 2.5.4 due to an inability to disable motion actuation
FXXX: Failure of Success Criterion 2.5.4 due to disrupting or disabling system level features which allow the user to disable motion actuation
 SHARE BACK TO TOP
2.5.5
Target Size
Level AAA
(Added in 2.1)
The size of the target for pointer inputs is at least 44 by 44 CSS pixels except when:  Hide full description

Equivalent: The target is available through an equivalent link or control on the same page that is at least 44 by 44 CSS pixels;

Inline: The target is in a sentence or block of text;

User Agent Control: The size of the target is determined by the user agent and is not modified by the author;

Essential: A particular presentation of the target is essential to the information being conveyed.

 Understanding 2.5.5
 Hide techniques and failures for 2.5.5
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.5.5
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Ensuring that touch targets are at least 44 by 44 CSS pixels.
Providing a mechanism to change the size of the target independent of magnification.
Failures for Success Criterion 2.5.5
Failure of success criterion 2.5.3 due to target size being less than 44 by 44 CSS pixels.
Failure of success criterion 2.5.3 due to target size of a paragraph that is also a link being less than 44 x 44 CSS pixels.
 SHARE BACK TO TOP
2.5.6
Concurrent Input Mechanisms
Level AAA
(Added in 2.1)
Web content does not restrict use of input modalities available on a platform except where the restriction is essential, required to ensure the security of the content, or required to respect user settings.

 Understanding 2.5.6
 Hide techniques and failures for 2.5.6
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 2.5.6
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

@@ Only using high-level, input-agnostic event handlers (focus, blur, click) in Javascript (operating systems/UAs fire these events for all input mechanisms).
Failures for Success Criterion 2.5.6
F98: Failure due to interactions being limited to touch-only on touchscreen devices
 SHARE BACK TO TOP
Principle 3 – Understandable
Information and the operation of the user interface must be understandable.

Guideline 3.1 – Readable
Make text content readable and understandable.
3.1.1
Language of Page
Level A
The default human language of each Web page can be programmatically determined.

 Understanding 3.1.1
 Hide techniques and failures for 3.1.1
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.1.1
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

H57: Using language attributes on the html element
 SHARE BACK TO TOP
3.1.2
Language of Parts
Level AA
The human language of each passage or phrase in the content can be programmatically determined except for proper names, technical terms, words of indeterminate language, and words or phrases that have become part of the vernacular of the immediately surrounding text.

 Understanding 3.1.2
 Hide techniques and failures for 3.1.2
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.1.2
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

H58: Using language attributes to identify changes in the human language
 SHARE BACK TO TOP
3.1.3
Unusual Words
Level AAA
A mechanism is available for identifying specific definitions of words or phrases used in an unusual or restricted way, including idioms and jargon.

 Understanding 3.1.3
 Hide techniques and failures for 3.1.3
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.1.3
Note: Other techniques may also be sufficient if they meet the success criterion. See [Understanding Techniques.](https://www.w3.org/TR/2014/NOTE-UNDERSTANDING-WCAG20-20140916/understanding-techniques.html#understanding-techniques)

Situation A: If the word or phrase has a unique meaning within the Web page:
G101: Providing the definition of a word or phrase used in an unusual or restricted way
G55: Linking to definitions
H40: Using description lists
H60: Using the link element to link to a glossary
G112: Using inline definitions
H54: Using the dfn element to identify the defining instance of a word
G101: Providing the definition of a word or phrase used in an unusual or restricted way
G55: Linking to definitions
H40: Using description lists
H60: Using the link element to link to a glossary
G62: Providing a glossary
G70: Providing a function to search an online dictionary
Situation B: If the word or phrase means different things within the same Web page:
G101: Providing the definition of a word or phrase used in an unusual or restricted way
G55: Linking to definitions
H40: Using description lists
H60: Using the link element to link to a glossary
G112: Using inline definitions
H54: Using the dfn element to identify the defining instance of a word
 SHARE BACK TO TOP
3.1.4
Abbreviations
Level AAA
A mechanism for identifying the expanded form or meaning of abbreviations is available.

 Understanding 3.1.4
 Hide techniques and failures for 3.1.4
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.1.4
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Situation A: If the abbreviation has only one meaning within the Web page:
G102: Providing the expansion or explanation of an abbreviation
G97: Providing the first use of an abbreviation immediately before or after the expanded form
G55: Linking to definitions
H28: Providing definitions for abbreviations by using the abbr element
G102: Providing the expansion or explanation of an abbreviation
G55: Linking to definitions
G62: Providing a glossary
H60: Using the link element to link to a glossary
G70: Providing a function to search an online dictionary
H28: Providing definitions for abbreviations by using the abbr element
Situation B: If the abbreviation means different things within the same Web page:
G102: Providing the expansion or explanation of an abbreviation
G55: Linking to definitions
H28: Providing definitions for abbreviations by using the abbr element
 SHARE BACK TO TOP
3.1.5
Reading Level
Level AAA
When text requires reading ability more advanced than the lower secondary education level after removal of proper names and titles, supplemental content, or a version that does not require reading ability more advanced than the lower secondary education level, is available.

 Understanding 3.1.5
 Hide techniques and failures for 3.1.5
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.1.5
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G86: Providing a text summary that can be understood by people with lower secondary education level reading ability
G103: Providing visual illustrations, pictures, and symbols to help explain ideas, events, and processes
G79: Providing a spoken version of the text
G153: Making the text easier to read
G160: Providing sign language versions of information, ideas, and processes that must be understood in order to use the content
 SHARE BACK TO TOP
3.1.6
Pronunciation
Level AAA
A mechanism is available for identifying specific pronunciation of words where meaning of the words, in context, is ambiguous without knowing the pronunciation.

 Understanding 3.1.6
 Hide techniques and failures for 3.1.6
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.1.6
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G120: Providing the pronunciation immediately following the word
G121: Linking to pronunciations
G62: Providing a glossary
G163: Using standard diacritical marks that can be turned off
H62: Using the ruby element
 SHARE BACK TO TOP
Guideline 3.2 – Predictable
Make Web pages appear and operate in predictable ways.
3.2.1
On Focus
Level A
When any user interface component receives focus, it does not initiate a change of context.

 Understanding 3.2.1
 Hide techniques and failures for 3.2.1
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.2.1
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G107: Using "activate" rather than "focus" as a trigger for changes of context
Note: A change of content is not always a change of context. This success criterion is automatically met if changes in content are not also changes of context.
Failures for Success Criterion 3.2.1
F55: Failure of Success Criteria 2.1.1, 2.4.7, and 3.2.1 due to using script to remove focus when focus is received
 SHARE BACK TO TOP
3.2.2
On Input
Level A
Changing the setting of any user interface component does not automatically cause a change of context unless the user has been advised of the behavior before using the component.

 Understanding 3.2.2
 Hide techniques and failures for 3.2.2
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.2.2
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G80: Providing a submit button to initiate a change of context
H32: Providing submit buttons
H84: Using a button with a select element to perform an action
G13: Describing what will happen before a change to a form control that causes a change of context to occur is made
SCR19: Using an onchange event on a select element without causing a change of context
Note: A change of content is not always a change of context. This success criterion is automatically met if changes in content are not also changes of context.
Failures for Success Criterion 3.2.2
F36: Failure of Success Criterion 3.2.2 due to automatically submitting a form and given a value
F37: Failure of Success Criterion 3.2.2 due to launching a new window without prior warning when the selection of a radio button, check box or select list is changed
 SHARE BACK TO TOP
3.2.3
Consistent Navigation
Level AA
Navigational mechanisms that are repeated on multiple Web pages within a set of Web pages occur in the same relative order each time they are repeated, unless a change is initiated by the user.

 Understanding 3.2.3
 Hide techniques and failures for 3.2.3
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.2.3
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G61: Presenting repeated components in the same relative order each time they appear
Failures for Success Criterion 3.2.3
F66: Failure of Success Criterion 3.2.3 due to presenting navigation links in a different relative order on different pages
 SHARE BACK TO TOP
3.2.4
Consistent Identification
Level AA
Components that have the same functionality within a set of Web pages are identified consistently.

 Understanding 3.2.4
 Hide techniques and failures for 3.2.4
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.2.4
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G197: Using labels, names, and text alternatives consistently for content that has the same functionality
Note 1: Text alternatives that are “consistent” are not always “identical.” For instance, you may have an graphical arrow at the bottom of a Web page that links to the next Web page. The text alternative may say “Go to page 4.” Naturally, it would not be appropriate to repeat this exact text alternative on the next Web page. It would be more appropriate to say “Go to page 5”. Although these text alternatives would not be identical, they would be consistent, and therefore would satisfy this Success Criterion.
Note 2: A single non-text-content-item may be used to serve different functions. In such cases, different text alternatives are necessary and should be used. Examples can be commonly found with the use of icons such as check marks, cross marks, and traffic signs. Their functions can be different depending on the context of the Web page. A check mark icon may function as “approved”, “completed”, or “included”, to name a few, depending on the situation. Using “check mark” as text alternative across all Web pages does not help users understand the function of the icon. Different text alternatives can be used when the same non-text content serves multiple functions.
Failures for Success Criterion 3.2.4
F31: Failure of Success Criterion 3.2.4 due to using two different labels for the same function on different Web pages within a set of Web pages
 SHARE BACK TO TOP
3.2.5
Change on Request
Level AAA
Changes of context are initiated only by user request or a mechanism is available to turn off such changes.

 Understanding 3.2.5
 Hide techniques and failures for 3.2.5
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.2.5
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Situation A: If the Web page allows automatic updates:
G76: Providing a mechanism to request an update of the content instead of updating automatically
Situation B: If automatic redirects are possible:
SVR1: Implementing automatic redirects on the server side instead of on the client side
G110: Using an instant client-side redirect
H76: Using meta refresh to create an instant client-side redirect
Situation C: If the Web page uses pop-up windows:
Including pop-up windows using one of the following techniques:
H83: Using the target attribute to open a new window on user request and indicating this in link text
SCR24: Using progressive enhancement to open new windows on user request
Situation D: If using an onchange event on a select element:
SCR19: Using an onchange event on a select element without causing a change of context
Failures for Success Criterion 3.2.5
F60: Failure of Success Criterion 3.2.5 due to launching a new window when a user enters text into an input field
F61: Failure of Success Criterion 3.2.5 due to complete change of main content through an automatic update that the user cannot disable from within the content
F9: Failure of Success Criterion 3.2.5 due to changing the context when the user removes focus from a form element
F22: Failure of Success Criterion 3.2.5 due to opening windows that are not requested by the user
F52: Failure of Success Criterion 3.2.1 and 3.2.5 due to opening a new window as soon as a new page is loaded
F41: Failure of Success Criterion 2.2.1, 2.2.4, and 3.2.5 due to using meta refresh to reload the page
 SHARE BACK TO TOP
Guideline 3.3 – Input Assistance
Help users avoid and correct mistakes.
3.3.1
Error Identification
Level A
If an input error is automatically detected, the item that is in error is identified and the error is described to the user in text.

 Understanding 3.3.1
 Hide techniques and failures for 3.3.1
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.3.1
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Situation A: If a form contains fields for which information from the user is mandatory.
G83: Providing text descriptions to identify required fields that were not completed
ARIA21: Using Aria-Invalid to Indicate An Error Field
SCR18: Providing client-side validation and alert
Situation B: If information provided by the user is required to be in a specific data format or of certain values.
ARIA18: Using aria-alertdialog to Identify Errors
ARIA19: Using ARIA role=alert or Live Regions to Identify Errors
ARIA21: Using Aria-Invalid to Indicate An Error Field
G84: Providing a text description when the user provides information that is not in the list of allowed values
G85: Providing a text description when user input falls outside the required format or values
SCR18: Providing client-side validation and alert
SCR32: Providing client-side validation and adding error text via the DOM
 SHARE BACK TO TOP
3.3.2
Labels or Instructions
Level A
Labels or instructions are provided when content requires user input.

 Understanding 3.3.2
 Hide techniques and failures for 3.3.2
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.3.2
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G131: Providing descriptive labels
ARIA1: Using the aria-describedby property to provide a descriptive label for user interface controls
ARIA9: Using aria-labelledby to concatenate a label from several text nodes
ARIA17: Using grouping roles to identify related form controls
G89: Providing expected data format and example
G184: Providing text instructions at the beginning of a form or set of fields that describes the necessary input
G162: Positioning labels to maximize predictability of relationships
G83: Providing text descriptions to identify required fields that were not completed
H90: Indicating required form controls using label or legend
H44: Using label elements to associate text labels with form controls
H71: Providing a description for groups of form controls using fieldset and legend elements
G167: Using an adjacent button to label the purpose of a field
Note: The techniques at the end of the above list should be considered “last resort” and only used when the other techniques cannot be applied to the page. The earlier techniques are preferred because they increase accessibility to a wider user group.
Failures for Success Criterion 3.3.2
F82: Failure of Success Criterion 3.3.2 by visually formatting a set of phone number fields but not including a text label
 SHARE BACK TO TOP
3.3.3
Error Suggestion
Level AA
If an input error is automatically detected and suggestions for correction are known, then the suggestions are provided to the user, unless it would jeopardize the security or purpose of the content.

 Understanding 3.3.3
 Hide techniques and failures for 3.3.3
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.3.3
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Situation A: If a mandatory field contains no information:
G83: Providing text descriptions to identify required fields that were not completed
ARIA2: Identifying a required field with the aria-required property
Situation B: If information for a field is required to be in a specific data format:
ARIA18: Using aria-alertdialog to Identify Errors
G85: Providing a text description when user input falls outside the required format or values
G177: Providing suggested correction text
SCR18: Providing client-side validation and alert
SCR32: Providing client-side validation and adding error text via the DOM
Situation C: Information provided by the user is required to be one of a limited set of values:
ARIA18: Using aria-alertdialog to Identify Errors
G84: Providing a text description when the user provides information that is not in the list of allowed values
G177: Providing suggested correction text
SCR18: Providing client-side validation and alert
SCR32: Providing client-side validation and adding error text via the DOM
 SHARE BACK TO TOP
3.3.4
Error Prevention (Legal, Financial, Data)
Level AA
For Web pages that cause legal commitments or financial transactions for the user to occur, that modify or delete user-controllable data in data storage systems, or that submit user test responses, at least one of the following is true:  Hide full description

Reversible: Submissions are reversible.

Checked: Data entered by the user is checked for input errors and the user is provided an opportunity to correct them.

Confirmed: A mechanism is available for reviewing, confirming, and correcting information before finalizing the submission.

 Understanding 3.3.4
 Hide techniques and failures for 3.3.4
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.3.4
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Situation A: If an application causes a legal transaction to occur, such as making a purchase or submitting an income tax return:
G164: Providing a stated time within which an online request (or transaction) may be amended or canceled by the user after making the request
G98: Providing the ability for the user to review and correct answers before submitting
G155: Providing a checkbox in addition to a submit button
Situation B: If an action causes information to be deleted:
G99: Providing the ability to recover deleted information
G168: Requesting confirmation to continue with selected action
G155: Providing a checkbox in addition to a submit button
Situation C: If the Web page includes a testing application:
G98: Providing the ability for the user to review and correct answers before submitting
G168: Requesting confirmation to continue with selected action
 SHARE BACK TO TOP
3.3.5
Help
Level AAA
Context-sensitive help is available.

 Understanding 3.3.5
 Hide techniques and failures for 3.3.5
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 3.3.5
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Situation A: If a form requires text input:
G71: Providing a help link on every Web page
G193: Providing help by an assistant in the Web page
G194: Providing spell checking and suggestions for text input
G184: Providing text instructions at the beginning of a form or set of fields that describes the necessary input
Situation B: If a form requires text input in an expected data format:
G89: Providing expected data format and example
G184: Providing text instructions at the beginning of a form or set of fields that describes the necessary input
 SHARE BACK TO TOP
3.3.6
Error Prevention (All)
Level AAA
For Web pages that require the user to submit information, at least one of the following is true:  Hide full description

Reversible: Submissions are reversible.

Checked: Data entered by the user is checked for input errors and the user is provided an opportunity to correct them.

Confirmed: A mechanism is available for reviewing, confirming, and correcting information before finalizing the submission.

 Understanding 3.3.6
 SHARE BACK TO TOP
Principle 4 – Robust
Content must be robust enough that it can be interpreted by a wide variety of user agents, including assistive technologies.

Guideline 4.1 – Compatible
Maximize compatibility with current and future user agents, including assistive technologies.
4.1.1
Parsing
Level A
In content implemented using markup languages, elements have complete start and end tags, elements are nested according to their specifications, elements do not contain duplicate attributes, and any IDs are unique, except where the specifications allow these features.

Note 1: Start and end tags that are missing a critical character in their formation, such as a closing angle bracket or a mismatched attribute value quotation mark are not complete.

 Understanding 4.1.1
 Hide techniques and failures for 4.1.1
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 4.1.1
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

G134: Validating Web pages
G192: Fully conforming to specifications
H88: Using HTML according to spec
Ensuring that Web pages can be parsed by using one of the following techniques:
H74: Ensuring that opening and closing tags are used according to specification AND H93: Ensuring that id attributes are unique on a Web page AND H94: Ensuring that elements do not contain duplicate attributes
H75: Ensuring that Web pages are well-formed
Failures for Success Criterion 4.1.1
F70: Failure of Success Criterion 4.1.1 due to incorrect use of start and end tags or attribute markup
F77: Failure of Success Criterion 4.1.1 due to duplicate values of type ID
[ SHARE](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#info-and-relationships)[ BACK TO TOP](https://www.w3.org/WAI/WCAG21/quickref/?currentsidebar=%23col_customize&showtechniques=111&tags=mobile&levels=aaa&techniques=advisory&technologies=js%2Cserver%2Cpdf%2Cflash%2Csl#top)
4.1.2
Name, Role, Value
Level A
For all user interface components (including but not limited to: form elements, links and components generated by scripts), the name and role can be programmatically determined; states, properties, and values that can be set by the user can be programmatically set; and notification of changes to these items is available to user agents, including assistive technologies.

Note 1: This success criterion is primarily for Web authors who develop or script their own user interface components. For example, standard HTML controls already meet this success criterion when used according to specification.

 Understanding 4.1.2
 Hide techniques and failures for 4.1.2
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 4.1.2
Note: Other techniques may also be sufficient if they meet the success criterion. See [Understanding Techniques.](https://www.w3.org/TR/2014/NOTE-UNDERSTANDING-WCAG20-20140916/understanding-techniques.html#understanding-techniques)

Situation A: If using a standard user interface component in a markup language (e.g., HTML):
ARIA14: Using aria-label to provide an invisible label where a visible label cannot be used
ARIA16: Using aria-labelledby to provide a name for user interface controls
G108: Using markup features to expose the name and role, allow user-settable properties to be directly set, and provide notification of changes
H91: Using HTML form controls and links
H44: Using label elements to associate text labels with form controls
H64: Using the title attribute of the frame and iframe elements
H65: Using the title attribute to identify form controls when the label element cannot be used
H88: Using HTML according to spec
Situation B: If using script or code to re-purpose a standard user interface component in a markup language:
Exposing the names and roles, allowing user-settable properties to be directly set, and providing notification of changes using one of the following techniques:
ARIA16: Using aria-labelledby to provide a name for user interface controls
Situation C: If using a standard user interface component in a programming technology:
G135: Using the accessibility API features of a technology to expose names and notification of changes
Situation D: If creating your own user interface component in a programming language:
G10: Creating components using a technology that supports the accessibility notification of changes
ARIA4: Using a WAI-ARIA role to expose the role of a user interface component
ARIA5: Using WAI-ARIA state and property attributes to expose the state of a user interface component
ARIA16: Using aria-labelledby to provide a name for user interface controls
Failures for Success Criterion 4.1.2
F59: Failure of Success Criterion 4.1.2 due to using script to make div or span a user interface control in HTML without providing a role for the control
F15: Failure of Success Criterion 4.1.2 due to implementing custom controls that do not use an accessibility API for the technology, or do so incompletely
F20: Failure of Success Criterion 1.1.1 and 4.1.2 due to not updating text alternatives when changes to non-text content occur
F68: Failure of Success Criterion 4.1.2 due to a user interface control not having a programmatically determined name
F79: Failure of Success Criterion 4.1.2 due to the focus state of a user interface component not being programmatically determinable or no notification of change of focus state available
F86: Failure of Success Criterion 4.1.2 due to not providing names for each part of a multi-part form field, such as a US telephone number
F89: Failure of Success Criteria 2.4.4, 2.4.9 and 4.1.2 due to not providing an accessible name for an image which is the only content in a link
 SHARE BACK TO TOP
4.1.3
Status Messages
Level AA
(Added in 2.1)
In content implemented using markup languages, status messages can be programmatically determined through role or properties such that they can be presented to the user by assistive technologies without receiving focus.

 Understanding 4.1.3
 Hide techniques and failures for 4.1.3
 Sufficient
 Advisory
 Failures
Sufficient Techniques for Success Criterion 4.1.3
Note: Other techniques may also be sufficient if they meet the success criterion. See Understanding Techniques.

Situation A: If a status message advises on the success or results of an action, or the state of an application:
ARIA22: Using role=status to present status messages
G199: Providing success feedback when data is submitted successfully
Situation B: If a status message conveys a suggestion, or a warning on the existence of an error:
ARIA19: Using ARIA role=alert or Live Regions to Identify Errors
G83: Providing text descriptions to identify required fields that were not completed
G84: Providing a text description when the user provides information that is not in the list of allowed values
G85: Providing a text description when user input falls outside the required format or values
G177: Providing suggested correction text
G194: Providing spell checking and suggestions for text input
Situation C: If a status message conveys information on the progress of a process:
ARIA23: Using role=log to identify sequential information updates
Using role="progressbar" (future link)
ARIA22: Using role=status to present status messages AND G193: Providing help by an assistant in the Web page
Failures for Success Criterion 4.1.3
Using role="alert" or aria-live="assertive" on content which is not important and time-sensitive (future link)
Using a visibilitychange event to hide or display a document without switching the document's live regions between active and inactive (future link)