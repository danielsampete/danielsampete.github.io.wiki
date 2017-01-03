REQUIREMENTS:

rvm(https://rvm.io/rvm/install), jekyll(https://jekyllrb.com/docs/installation/)


Step 0:

```
git clone https://github.com/danielsampete/danielsampete.github.io
cd danielsampete.github.io
bundle install
```

Step 1:Add the repository you want as a submodule and name the submodule repo with an underscore (eg. _xyz instead of _test_wiki in the following command)
```
git submodule add https://github.com/danielsamfdo/testwiki.wiki.git _test_wiki && git submodule init && git submodule update
```

Step 2:
Initial Configuration
Add the following to _config.yml. We need to add all the markdown files from your github wiki as a collection. So initially we need to create a directory that is specific to that collection of documents you want to display in your website. Here testwikicollection is the name of a collection of documents. You can update the name of the collection. Make sure you update it in both the places (type and the one below collections). We have added here the path of the submodule initialized in step1(_test_wiki) and so the path is test_wiki.

```
collections:
  testwikicollection:
    output: true
defaults:
  - 
    scope:
      path: "test_wiki"
      type: testwikicollection
    values:
      layout: documentation
```

Step 3:
We need to make a directory which is preceeded with an underscore and contains the collection name 
```
For eg
make a directory _testwikicollection
```
Step 4:
In the File RakeFile, update it accordingly 
SOURCE = "_test_wiki" 
DESTINATION = "_testwikicollection"

Step 5:
Run the following command. This rake task generates the front matter variables that is required for every md file and generates new files in the new directory you had created(eg. _testwikicollection). You can find the rake task in the file named Rakefile

```
rake add_front_matter
```

But please note that the following should be present in the markdown files
For a single level You need to add header 1 and ordering which is the primary ordering of the first levels of the hierarchy

```
[comment]: # "title: Requisities"
[comment]: # "ordering: 30"
[comment]: # "header: 1"
```

For the second level You need to add header 1 for giving the heading name to all the elements in the second level and add this as a comment to your first element of the second level. Ordering is the primary ordering of the first levels of the hierarchy. 

Here name denotes the first level heading to give to the parent level if this is the first element in the second level, which can be determined based on secondary_ordering.

```
[comment]: # "title: CORE TESTING PAGE"
[comment]: # "ordering: 6"
[comment]: # "header: 1"
[comment]: # "name: Testing Started" 
[comment]: # "secondary_ordering: 1"
```

 If header is 0, and this is not the first element in the secondary level and the heading will be based on the title that you give and an example of the comments in the markdown file is as follows.

```
[comment]: # "title: Overview"
[comment]: # "ordering: 20"
[comment]: # "header: 0"
[comment]: # "secondary_ordering: 30"
```


Step 6:
Check the following in the file _layouts/documentation.html. You need to add your collection name here instead of site.testwikicollection, add site.yourcollectionname as specified in the _config

```
{% assign items_grouped = site.testwikicollection | sort: 'primary_order' | group_by: 'primary_order' %}
```

Step 7:

```
jekyll serve
```

You should see the server running on localhost:4000, You can view your site here.

Step 8:

Add crontab

```
crontab -e
```
Add the following on the editor that appears

Based on where your rake executable is please add it. If u use rvm , it should be similar to 

```
*/01 * * * * cd /Users/danielsampetethiyagu/github/danielsampete.github.io && /Users/danielsampetethiyagu/.rvm/wrappers/ruby-2.3.3@global/rake wikiupdate >> /Users/danielsampetethiyagu/github/logfile 2>&1 ; date >> /Users/danielsampetethiyagu/github/logfile
```
The above works well on Linux machines(checked on Fedora) and on Mac OS.Please be sure to add sshkey. https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/

rake wikiupdate takes care of updating the repository by pulling the updated files from the submodule and then adding the files from pulled directory into the collections directory and adding the frontmatter yaml variables to the new files


If you manually want to publish to github wiki pages
please run the following

```
rake wikiupdate
```

The above task should be present in the rake file

Note: We could also do an ordering by just having a next pointer to the ID for both primary and secondary levels so that we only need to update 2 files at a maximum when we need to insert it.
One disadvantage about using ordering and secondary order is that we have to update many pages if we need to insert one in the middle, deletion and appending is relatively easy. Pro is that you only have to update one file. A hack to avoiding updating many pages when editing is to have large intervals, like the primary_order of all pages would be 100,200,300,400,500,600 if we have 6 primary levels and now we can insert 99 pages in between. We can apply the same to secondary ordering.
