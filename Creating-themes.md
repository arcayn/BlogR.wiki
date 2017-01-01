# PLEASE READ THIS ENTIRE GUIDE BEFORE CONTINUING
There are hundreds of reasons why you would want to create your own theme for BlogR, and we've attempted to make it as easy as possible. All that's required is knowledge of HTML and this guide!

## File format
Every essential file within a BlogR theme is HTML markup, with the exception of `rsspage.blg`. These can include JavaScript/CSS and anything else you would expect from an HTML file. `rsspage.blg` is an `XSL` file. Read about XSL [here](https://www.w3.org/Style/XSL/WhatIsXSL.html)
### A word about links
In all theme files it is important to use absolute links rather than relative links, as the theme contents will be placed in various different places around the installation, however if relative links are ESSENTIAL, then these locations are safe to use them (please note this is subject to change):
- `header.txt`, `newposthtml.txt` and `footer.txt` are used all around the server. **RELATIVE LINKS CANNOT BE USED**
- `archive.txt` is always placed in the directory `[blogr root]/archive`
- `rsspage.blg` is always placed in the directory `[blogr root]`

## Standard Abbreviations
4 abbreviations can be used in every file to represent things that will change from installation to installation
- `##wsn##` Represents the web server name (e.g. github.com)
- `##cwd##` Represents the path of the BlogR installation root folder (e.g. /demos/blogr)
- `##bgn##` Represents the blog name
- `##bgt##` Represents the blog title

## Structure
A BlogR theme consists of a zipped directory containing 5 files, these are: 
- footer.txt
- header.txt
- archive.txt
- newposthtml.txt
- rsspage.blg
- And any other files which the theme is dependent on

## Files
We're going to go through each file individually.

### header.txt
This is one of the most important files in the theme. This contents of this file is put at the top of every single page of the blog, except for the RSS page. This should contain:
- The <head> HTML section for every page on the blog
- A header containing the Blog Title, Blog Name and Navbar
- The opening <html> <body> tags etc.
- If you are using the same CSS across the entire blog, then this should be defined here

### footer.txt
Similarly to header.txt, this is placed at the bottom of every page in the blog. It should contain:
- Closing </html> </body> tags etc
- Markup for a website footer if you want one

### archive.txt
This is the page that will be presented whenever a user views the archive of the blog. It should contain all the HTML that you want for the archive page. The contents of this file will be placed between the header and the footer. 

While you can use standard abbreviations in this file, the abbreviation `%%arraydefs%%` will be replaced with a block of JavaScript code which will define the two variables `years` and `titles`. 

`years` is an array of every year the blog has been active, where the keys are the years. Every element of the array is a further array of every month within that year the blog has been active, where the key is the name of the month. Every element of that array is a further array, containing - in chronological order - the ID of every post within that month.

`titles` is an array of the titles that correspond to each ID, where the ID is the key (in int format) and the title is the value (in string format)

You can choose to display posts however you wish, but there is a pre-included file within the `archive` directory, called `post-display.php`. This file takes a GET variable `post`, equal to the ID of the post to display. This file will print a page identical to the blog homepage, but displaying only a single post, specified in the `post` GET variable

### newposthtml.txt
This is the file which defines the HTML for a post. The post data (ID, Title, Content etc.) will be inserted into this HTML and this will represent every post. Standard abbreviations can be used, but the following special abbreviations apply:
- `%pid%` The post ID
- `%title%` The post title
- `%date%` The date posted
- `%tags%` A number of html <a> elements containing links to each Tag wrapped in a `<p class="categories"></p>` tag
- `%content%` The post content in HTML

### rsspage.blg
This is a `.xsl` file which will be attatched to the `rss.xml` page. The standard abbreviations apply.

## Distribution
Once the files are made, all that remains is for you to place the directory into a zipped folder and distribute it to your clients however you wish. Theme installation is a one-click process through the admin panel.

## General Tips
- We advise to look through the two included themes to get a better understanding of how the themes work before you create your own
- As the Software changes, so will the constituents of a theme, so Watch this repo and stay updated on how you need to keep your theme updated!
