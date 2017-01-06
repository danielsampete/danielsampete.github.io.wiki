Github view for GNS wiki pages and Mkdocs are similar

Github view for GNS wiki pages and Jekyll were not quite similar for fenced codeblock, u have to enforce a newline before a fenced codeblock(```) for it to appear in the same preview as github. I checked out the other markdown processors provided by jekyll: redcarpet and rdiscount. But they were unable to give the same preview as well. So we can use the kramdown convertor with the Github Flavoured Markdown to process it. The differences in the preview were also found in the tasks list and the emojis which we probably wont be using. Examples of github preview https://github.com/danielsamfdo/testwiki/wiki/Test-wiki and example of same page using jekyll kramdown with GFM is in http://danielsamfdodocs.esy.es/gns_wiki_collection/test_wiki.html . For the mkdocs as well, the result were similar and they generated the same kind of html code. Autolinking of urls ie if you just type www.google.com does not get converted to an anchor tag as in github.

Mkdocs is relatively less popular to jekyll (ref: https://www.staticgen.com/) and does not provide a clean seperation for files other than md files as they(mkdocs) are targeted specifically towards documentation and there was no reference for having multiple layouts. To provide the view of a complete website including documentation we would be working on a single layout and writing code that distinguishes between documentation pages and other pages. 


Jekyll has multiple layouts that each page can take on, and they can be specified using front matter variables. Seperation for files other than md is also present and Jekyll is highly used and popular

The front matter must be the first thing in the markdown files that need to be processed by Jekyll and would be similar to the following snippet. It can have a valid YAML set between triple-dashed lines so that jekyll can process them

```
---
---
TBD
```

For example of a file that has an empty set of triple dashed lines in a wiki page: 
![alt text](https://s30.postimg.org/gpbuzbds1/ttest.png "Triple dashed lines")




For specifying a default layout, we can add it as a jekyll collection and specify the default layout as such
```
git clone https://github.com/mobilityFirst/GNS.wiki.git _gns_wiki
mkdir _gns_wiki_collection
cp -r _gns_wiki/ _gns_wiki_collection
```

We need to add two lines of three dashes for the markdown files to specify that it should be processed by jekyll. We could then specify the default title as in the following snippet. Then we need to specify the default layout the collection would take on in a _config file.
```
defaults:
  - scope:
      path: ""
      type: gns_wiki_collection
    values:
      layout: docs
      title: Documentation
```
The title corresponds to the entry that comes at the top of the browser near the fav icon.
```
<title>Documentation</title>
```

If we want to customize what title for eachfile, then our script needs to add the title inside the front matter variable.


Adding a new entry would require that we pull new changes
Run a script to add front matter variables.

1) cd sidebar_gen

2) update the sidebar.txt with your requirements

3) python sidebar_gen.py

Then we need to build the static site and then publish it to github pages or our webserver
