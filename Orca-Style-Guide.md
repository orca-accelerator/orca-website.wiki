# 1. Formatting, Layout, and Structure
This section is based on the [Microsoft Style Guide](https://learn.microsoft.com/en-us/style-guide/welcome/) and [Portland State University (PSU) editorial standards](https://docs.google.com/document/d/e/2PACX-1vTR7Yq6AMO5FJxqoPeR4kb-3kjgGYfkFXkk0G80Pd-JbvBwoH7LKXf17RrKF3z5wGh-PJc8ULXtP-Nj/pub). 

These recommendations prioritize the technical clarity of the Microsoft Style Guide while adhering to PSU's branding and academic conventions where applicable to streamline the content of the ORCA site.
##  Structure and Layout
### Headings and Subheadings
* Use sentence-style capitalization for all headings (capitalize only the first word and proper nouns).
* Keep headings concise and descriptive. 
* Focus on the user's goal (e.g., "Submit a job" rather than "Job Submission").
* Maintain a clear hierarchy. Use Heading 1 for page titles, Heading 2 for major sections, and Heading 3 for subsections.
### Lists
* Use numbered lists for sequential steps that the user must perform in order.
* Use bulleted lists for sets of options, features, or items where order does not matter.
* Ensure list items are parallel in structure (e.g., all start with a verb or all start with a noun).
##  Formatting
### UI Elements
* Use bold formatting for user interface elements, including button names, menu items, dialog box titles, and keys (e.g., Enter, Submit, File > Save).
* Do not use quotation marks or italics for UI elements.
### Code and Commands
* Use a monospace font (such as Courier New or a "Code" style) for command-line examples, directory paths, and file names.
* Separate long code blocks from the main text for readability.

# 2. Grammar and Punctuation
## Grammar
Try to veer toward simple language when writing. Plain language is easy to understand and reads like a conversation. 
### Person
* In grammar, person refers to the point of view represented by a statement and determines which pronoun to use.
* In general, use second person (you, your) to write as though you are speaking to the reader. It promotes a human, friendly tone. 
* Use first person point of view sparingly. The first person makes the text sound as though you are speaking from the reader’s point of view. Documentation should never use first person singular.
### Capitalization
* Use sentence-style capitalization for text, headings, and UI labels unless referring to a specific proper noun or official title.
* Capitalize "Portland State University" and "Orca" (when referring to the specific cluster). Do not capitalize "cluster," "node," or "supercomputer" unless they are part of a proper name or at the beginning of a sentence.
* Capitalize academic and administrative titles only when they immediately precede a name (e.g., "Professor Jane Doe"). Lowercase titles when they follow a name or stand alone (e.g., "Jane Doe, professor of computer science").
### Pronouns and Gender
* Don’t use gendered pronouns in generic references. Instead, try to use the second person (you, your). 
* Authors can also refer to a role as opposed to using gendered pronouns (customer, employee, or client). 
## Punctuation 
Punctuation provides vital clues for reader understanding. It's governed by well-documented rules. 
### Commas
* Use the Oxford comma (serial comma). Place a comma before the conjunction (and, or) in a list of three or more items (e.g., "nodes, jobs, and partitions").
### Exclamation Points
* Use exclamation points sparingly. Save them for when they will hold the most impact. 
### Periods
* Don’t use end punctuation in headlines, headings, subheadings, UI titles, UI text, or simple lists (three or fewer words per item).
* End all sentences with a period, even if they're only two words. Put one space, not two, after a period.
### Quotation Marks
* Use single quotation marks (' ') to indicate quoted material within a quotation. Double and single straight quotation marks can also be used to indicate feet and inches, respectively.
* Place closing quotation marks:
* * Outside commas and periods.
* * Inside other punctuation.
### Semicolons
* Sentences that contain semicolons are often complex. Try to simplify the sentence—break it into multiple sentences or a list—to eliminate the semicolon.
# 3. Vocabulary/terminology, Word Usage, and Acronyms
## General Terminology
* **Orca**: On first reference, use “ORCA (the Oregon Regional Computing Accelerator).” Thereafter, “Orca” is sufficient. Do not use “the Orca cluster” or “ORCA” (all caps). 
* **Cluster**: Refer to it as “the cluster,” “an HPC cluster,” or “Orca.” Avoid “machine,” “server,” or “supercomputer” in general documentation.
* **Node**: An individual computer within the cluster. 
* **Job**: A user’s computational task submitted to the scheduler. 
* **Slurm**: The workload scheduler and job manager used by many supercomputers and computing clusters. Always capitalized. It is a proper name, not an acronym. 
* **Module**: A software package managed by the module system. 
* **Filesystem**: Use to refer to the different storage spaces. Specify the path when possible for clarity. 
* Word Usage
* **Log in / Sign in**: Use "sign in" and "sign out" to refer to accessing the system or a web interface. Avoid "log in," "login," "log on," or "logon" unless explicitly matching a specific command or UI label (e.g., ssh login).
* **Select vs. Click**: Use "select" when referring to choosing an option, menu item, or button (e.g., "Select the Submit button"). Use "click" only when specifically referring to the physical action of clicking a mouse.
* **Ensure vs. Assure**: Use "ensure" to mean "make certain" (e.g., "Ensure your script is executable"). Use "assure" only when referring to giving someone confidence (e.g., "We assure you the data is safe").
* **File names**: Use precise file names in examples. When referring to a generic file, use a descriptive placeholder like filename.txt.
* **Setup**: One word when used as a noun or adjective (e.g., "the setup process"). Two words ("set up") when used as a verb (e.g., "to set up your environment").
* **Email**: No hyphen (not "e-mail"). Lowercase unless at the start of a sentence.
* **Internet/Web**: Lowercase "internet" and "web" in all instances (e.g., "web page," "website," "connect to the internet").
## Acronyms and Abbreviations
* First Reference: Always spell out an acronym on its first use in a document or webpage, followed by the acronym in parentheses. Example: "The High Performance Computing (HPC) cluster..."
### Common Acronyms:
* **HPC**: High Performance Computing.
* **CPU**: Central Processing Unit.
* **GPU**: Graphics Processing Unit.
* **RAM**: Random Access Memory (acceptable to use without spelling out if the audience is technical).
* **GB/TB**: Gigabyte/Terabyte (use space between number and unit: "100 GB").
* **URL**: Uniform Resource Locator (acceptable to use without spelling out).
* **SSH**: Secure Shell.
* **Pluralization**: Add a lowercase "s" to make an acronym plural (e.g., "CPUs," "GPUs"). Do not use an apostrophe (e.g., avoid "CPU's").
* **Articles**: Choose “a” or “an” based on the sound of the acronym’s first letter (e.g., “a GPU node”).

**Avoid**: Do not invent new acronyms for this guide. Use only standard industry terms.
# 4. Voice and Tone
## Voice
* Use active voice whenever possible. The subject should perform the action (e.g., "The scheduler manages resources," not "Resources are managed by the scheduler").
* Address the user directly as "you" (second person) to make instructions clear and engaging.
## Tone
* **Instructional Guides**: Procedural. Be direct and sequential. Focus on clarity and accuracy. 
* **Tutorials**: Educational: Explanatory. Connect concepts to user goals. 
* **Error Messages/ Troubleshooting**: Be diagnostic and actionable. State the problem, likely cause, and a clear next step.
* **Announcements/ Policy Updates**: Informative. Be professional, transparent, and concise. Highlight impact and actions needed. 
# 5. Accessibility Standards
Portland State University (PSU) adopts the World Wide Web Consortium’s (W3C) [Web Content Accessibility Guidelines (WCAG) 2](https://www.w3.org/WAI/standards-guidelines/wcag/) standards. The following guidelines based on the [Microsoft Style Guide’s Accessibility Guidelines and Requirements](https://learn.microsoft.com/en-us/style-guide/accessibility/accessibility-guidelines-requirements) aim to support compliance with these standards, per PSU’s [Digital Accessibility Policy](https://pdx.edu/policies/digital-accessibility). 
## Text and Readability 
### Brief, meaningful, and focused text
* Be especially clear and concise in instructions for product setup, basic features, input methods, and accessibility features. 
* * Use the simplest language appropriate for your content.
* * Avoid ALL CAPS, ensure [typeface readability](https://webaim.org/techniques/fonts/#readability), and use a minimum font size of at least 12 pt. 
* * Proofread for misspellings, grammar errors, and broken links. 
* Lead with what matters most, so readers know immediately where to focus their attention. 
* Keep paragraphs short and sentence structure simple. Aim for one verb per sentence. Read the text aloud and imagine it spoken by a screen reader. 
* Use parallel writing structures for similar things. For example, use singular nouns for each top-level heading. Or, use a verb to start each item in a list. 
* Spell out words **"like", "and", "plus",** and **"about"**. Screen readers can misread or skip text that uses special characters like the plus sign (+) and tilde (~). 
* Don’t force line breaks (also known as hard returns) within sentences and paragraphs. They may not work well in resized windows or with enlarged text. 
* Write brief but [meaningful link text](https://portlandstate.atlassian.net/servicedesk/customer/portal/1014/article/3123675155). Be descriptive—links should make sense without the surrounding text.
* * Use descriptive, contextually relevant, and unambiguous link text (avoid phrases like "Click here" or "Learn more”). Link text should indicate the link’s destination. This means users listening to or navigating via a list of links can differentiate between each link and its destination.
* * Uniform Resource Locators (URLs) should not be used as link text unless a URL is relevant content. In a document meant for digital and physical distribution, you might say, "Please visit Portland State University’s[ Office of Information Technology website](https://www.pdx.edu/technology) ([pdx.edu/technology](https://www.pdx.edu/technology/))." 
* Distinguish link text visually. Use redundant visual cues, such as both color and underline.
* * Links should be underlined and include a[ 3:1 contrast ratio with surrounding text](https://www.w3.org/WAI/WCAG22/Techniques/general/G145). 
## Using Content Structure and Location to Communicate
* Emphasize important points visually and stylistically. Lists, headings, and tables reinforce relationships between concepts. Provide a brief description of what a table contains immediately preceding it in the text, and use concise and specific column headings. 
* * Use images, graphics, and diagrams to dynamically supplement text.
* * Use columns, horizontal line separators, and empty (white) space strategically [to improve readability](https://portlandstate.atlassian.net/servicedesk/customer/portal/2/article/3123150883?source=search). 
* Use [heading levels](https://portlandstate.atlassian.net/servicedesk/customer/portal/1014/article/3123511315) instead of text formatting to communicate the hierarchy of content.
* * All content written under a heading should directly correspond to the heading. A section with a Heading 2 titled “dog breeds” should discuss topics related to dog breeds.
* * Only one Heading 1 should be present in each document. 
* * While it’s okay to skip heading levels when increasing in rank (from Heading 4 to Heading 2), a document should not skip heading levels when decreasing in rank (from Heading 2 to Heading 4) as this can confuse screen readers.
* Don’t use directional terms as the only clue to location. Left, right, up, down, above, and below aren’t very useful for people who use screen-reading software. Instead, use specific language that conveys context, such as “the first item in the following list” or “on the toolbar.” 
## Colors and Patterns 
* [Choose colors and patterns carefully](https://portlandstate.atlassian.net/servicedesk/customer/portal/1014/article/3123249157). High contrast may improve readability for people who have low vision. For people with some types of color blindness, certain color combinations are difficult to distinguish.
* Don’t convey information with color alone. For example, use both color and underlined text for links, and use pattern and color to differentiate information in charts and graphs. Remember that high-contrast personalization themes in Windows alter text color.
* Don’t hard-code colors. They can become illegible in high-contrast themes.
* Choose color combinations with a minimum contrast ratio of 4.5:1. Don’t use low-contrast or hard-to-read color combinations, such as light green and white or red and green.
* * Ensure appropriate [color contrast](https://webaim.org/resources/contrastchecker/) between foreground and background. 
* Don’t use screens or tints in art.
* Don’t use screened or shaded backgrounds, watermarks, or other images behind text. Reduced contrast makes text harder to read and hinders screen readers. 

# 8. Graphics, Design, and Media 
In general, use clean and simple graphic design. Provide alternate ways to get the information that's conveyed by pictures, multimedia, and image maps.
## Design
* Keep text within a rectangular grid for visibility and ease of scanning.
* [Format tables](https://portlandstate.atlassian.net/servicedesk/customer/portal/1014/article/3123347463) according to the [Web Content Accessibility Guidelines (WCAG) 2](https://www.w3.org/TR/WCAG20/).
* * Avoid merged cells and always designate properly formatted header rows and/or columns. Tables should be used for data only and not as a layout or design tool. 
* * **Use Header Rows/Columns**: All tables should have one header column, one header row, or both one header column and header row. Whether you choose to implement a header column, row, or both will depend on the situation and the information you’re communicating. 
* * **Avoid Tables for Layout**: Tables should only be used as a way to organize and present data; tables should not be used for formatting or design purposes.
* * **Keep Tables Simple**: Complex tables with merged cells, nested tables, or multiple levels of headers can be difficult to navigate and understand for users with disabilities. Whenever possible, simplify the table structure and break complex tables into simpler ones. 
* If you use frames, provide alternative pages without them.
* Don’t use scrolling marquees unless the customer has control over them. 
# 9. Images, Image Maps, and Multimedia
* Provide clear descriptions that don’t require pictures, or provide both. Make sure the reader can get the whole story from either the picture or the written description.
* Provide brief, accurate [alternative (alt) text](https://portlandstate.atlassian.net/servicedesk/customer/portal/1014/article/3123347473) for elements other than live text, including graphics, audio, video, animations, GIFs, and pictures of text. Describe the element in a way that conveys useful information to the reader. For complex elements, link to a separate page with more details.
* * Alt text should present content and function versus a detailed description. 
* * If an image is a link or hotspot, alt text must describe the link’s function. 
* * Words like "picture of," "image of," or "link to" are redundant. Screen reading software already identifies images and links by default. 
* * Alt text should be as succinct as possible. 
* Provide closed-captioning, transcripts, or descriptions of [audio and video content](https://portlandstate.atlassian.net/servicedesk/customer/portal/1014/article/3122954254).
* * Include accurate, synchronized captions, an accompanying transcript, and audio descriptions for any visual elements not accompanied by accurate, equivalent audio. 
* Provide text links in addition to image maps.
* Plan links and image-map links to support Tab key navigation with bidirectional text.