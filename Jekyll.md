# Jekyll


1. install `gem install jekyll`
2. create new blog `jekyll new blog`
3. init git

	```
	cd blog
	git init .
	```
4. change markdown engine

	```
	gem install redcarpet
	```
5. modify `_config.yml`

	```
	markdown: redcarpet
redcarpet:
  extensions: ["no_intra_emphasis", "fenced_code_blocks", "autolink", "strikethrough", "superscript"]
  ```
	
[Markdown引擎折腾记](http://sunnotes.com/code/2013/10/05/change-markdown-engine/)
[Github flavored Markdown and pygments highlighting in Jekyll](http://stackoverflow.com/questions/13464590/github-flavored-markdown-and-pygments-highlighting-in-jekyll)

