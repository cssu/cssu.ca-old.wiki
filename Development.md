### View the `draft` site

cssu.ca uses [Travis CI](https://travis-ci.org/cssu/cssu.ca) to [continuously deploy the `draft` branch to Heroku](http://docs.travis-ci.com/user/deployment/heroku/).

Visit <http://draft.cssu.ca/> to view the current state of the site on the `draft` branch.

### Viewing the site locally

You should have Ruby 2.2.1 and Python 2.7.x (for [Pygments][pygments]) installed. I recommend using [rbenv][] and [pyenv][] to manage your Ruby & Python installations.

First, you'll need [bundler][]:

```bash
gem install bundler
```

Bundle the required gems:

```bash
bundle install
```

Then clone this repository and serve the site locally:

```bash
git clone git@github.com:cssu/cssu.cdf.toronto.edu.git
cd cssu.cdf.toronto.edu/
jekyll serve
```

You can use the `watch` flag when developing to instantly see the changes that you've made.

```bash
jekyll serve --watch
```

_NOTE: Changes to `config.yml` will not be instantly applied; you'll need to restart the server._

### Branching

Use the `draft` branch to make any updates to the website. Whenever you want to publish your changes to the website, merge `draft` into `master` and then deploy:

```bash
# After making updates, merge `draft` into `master`
git checkout master
git merge draft

# Deploy to CDF (see 'Deploying' below for steps to set up the cdf remote)
git push cdf master
```

_IMPORTANT: It's okay for commits on_ `draft` _to contain bugs/issues, but_ `master` _should always point to a commit that is ready to be published._

##### Pulling upstream changes

Whenever you need to pull upstream changes into your local branch, or update your feature branch with the latest `draft` changes, please _rebase_ instead of _merge_. This will apply your changes on top of the upstream branch, avoiding messy merge commits.

Pulling `draft` changes from upstream:

```bash
git checkout draft
git pull --rebase
```

Updating your feature branch with `draft` changes:

```bash
git checkout feature/cssu-now-selling-beer
git pull --rebase origin draft

# If you've already pushed commits to origin, 
# you must force push your feature branch after rebasing:
git push --force
```

If someone else is working on the same feature branch as you, they would then have to overwrite their local branch with the rebased one you just pushed:

```bash
git checkout feature/cssu-now-selling-beer
git fetch
git reset --hard origin/feature/cssu-now-selling-beer
```

[jekyll]:   http://jekyllrb.com/ "Jekyll"
[pygments]: http://pygments.org/ "Pygments"
[rbenv]:    https://github.com/sstephenson/rbenv
[pyenv]:    https://github.com/yyuu/pyenv
[bundler]:  http://bundler.io/