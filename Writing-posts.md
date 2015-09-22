Two kinds of posts are on [cssu.ca][cssu]: _Events_ and _News_. To create a new post:

1. Create a new branch from `draft` and name it `post/<title>` where `<title>` is a short name of your post. Either use Git on your computer, or simply use the GitHub interface to create the branch:

    ![Create a git branch](https://cloud.githubusercontent.com/assets/2177366/5790025/0418bf82-9e54-11e4-856f-47922db64d80.png)

2. Create a new [Markdown][markdown] file in either `_posts/events` or `_posts/news`, and follow the naming convention of `yyyy-MM-dd-title.md`, where `yyyy` is the year, `MM` is the month of the year, `dd` is the day in the month, and `title` is a lowercase, dash-separated title of the post. See [existing posts](https://github.com/cssu/cssu.ca/tree/master/_posts/events) for examples. You can also use the [PostGen tool](http://cssu.github.io/postgen/) for creating the Markdown files.

3. Add [Jekyll frontmatter](http://jekyllrb.com/docs/frontmatter/) to the top of the new file, with a minimum of the following:
    
    ```md
    ---
    layout: post
    title:  "Example title"
    description: "Example description"
    date:   yyyy-MM-dd
    categories: <events|news>
    ---
    ```
4. Write the content of your post below the frontmatter. The syntax is similar to [GitHub Flavored Markdown](https://help.github.com/articles/github-flavored-markdown/), including fenced code blocks.
5. (Optional) Preview the site on your computer by [setting up Ruby and Jekyll](https://github.com/cssu/cssu.ca/wiki/Development#viewing-the-site-locally).
6. Create a pull request from your branch onto `draft` and assign it to @qasim for review.

Once your pull request is merged into `draft`, your post will be available on <https://draft.cssu.ca>, and will show up on <https://cssu.ca> when we deploy the site.

[cssu]:     https://cssu.ca
[markdown]: http://daringfireball.net/projects/markdown/syntax
