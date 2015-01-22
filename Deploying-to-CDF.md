If you've already added your public key to `authorized_keys`, skip to [Clone this repository and add a remote to deploy to CDF](#clone-this-repository-and-add-a-remote-to-deploy-to-cdf)

##### Login to CDF as _cssuwww_

```bash
ssh -t g4name@dbsrv1.cdf.toronto.edu "sudo -u cssuwww /bin/bash"
```

(Where _g4name_ is your actual CDF username)

##### Add your public SSH key to `authorized_keys`

```bash
nano ~cssuwww/.ssh/authorized_keys
# Paste your public key into a new line in the file
```

##### Clone this repository and add a remote to deploy to CDF

On your local machine:

```bash
git clone git@github.com:cssu/cssu.cdf.toronto.edu.git
git remote add cdf cssuwww@dbsrv1.cdf.toronto.edu:cssu.cdf.toronto.edu.git
```

Finally, to deploy the site, push your changes to the `cdf` remote:

```bash
git push cdf master  # This will trigger a hook to build & serve the site on CDF
```

_Bonus: Now that you've added your SSH key to the cssuwww account, you can log in via SSH by simply running_ `ssh cssuwww@dbsrv1.cdf.toronto.edu`

### Deploying from scratch

##### Login to CDF as _cssuwww_

```bash
ssh -t g4name@dbsrv1.cdf.toronto.edu "sudo -u cssuwww /bin/bash"
```

(Where _g4name_ is your actual CDF username)

##### Install ruby via [rbenv](https://github.com/sstephenson/rbenv)

```bash
git clone https://github.com/sstephenson/rbenv.git ~/.rbenv
git clone https://github.com/sstephenson/ruby-build.git ~/.rbenv/plugins/ruby-build
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
source ~/.bashrc
rbenv install 2.1.2
```

##### Install Jekyll

```bash
gem install jekyll
```

##### Set up the remote repository

```bash
git clone --bare git@github.com:cssu/cssu.cdf.toronto.edu.git ~/cssu.cdf.toronto.edu.git
cd cssu.cdf.toronto.edu.git/
```

##### Configure the _pre-receive_ hook

Paste into `~/cssu.cdf.toronto.edu.git/hooks/pre-receive`:

```bash
#!/bin/bash -l
set -e

# Set UTF-8 as default locale
export LC_ALL="C.UTF-8"

GIT_REPO=$HOME/cssu.ca.git
TMP_GIT_CLONE=$HOME/tmp/cssu.ca
PUBLIC_WWW=/space/data/www/cssu/htdocs

remove_tmp_repo () {
  # Remove the temporary repo
  cd ~
  rm -rf $TMP_GIT_CLONE
}
# If there's an error, always remove the temporary repo
trap remove_tmp_repo ERR

# Clone the bare repo into a temporary repo with a working copy
git clone $GIT_REPO $TMP_GIT_CLONE

# Enter the working directory
cd $TMP_GIT_CLONE

# Use Jekyll to generate the static site
echo "Building Jekyll site..."
bundle install && bundle exec jekyll build

echo "Successfully built Jekyll site!"

# Copy the static site to htdocs, ignoring specific files
echo "Copying site to $PUBLIC_WWW ..."
if [ -r .rsyncexclude ]; then
  rsync --archive --delete --exclude-from=.rsyncexclude _site/ $PUBLIC_WWW
else
  rsync --archive --delete _site/ $PUBLIC_WWW
fi
echo "Done copying!"

# Remove the temporary repo
remove_tmp_repo
```

##### Set the hook to be executable

```bash
chmod u+x ~/cssu.cdf.toronto.edu.git/hooks/pre-receive
```

Then see [Clone this repository and add a remote to deploy to CDF](#clone-this-repository-and-add-a-remote-to-deploy-to-cdf) to deploy from your local machine.