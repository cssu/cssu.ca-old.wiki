When commits are pushed to the `master` branch, Travis CI will automatically deploy the site to CDF. See [`.travis.yml`](https://github.com/cssu/cssu.ca/blob/draft/.travis.yml) and [`deploy.sh`](https://github.com/cssu/cssu.ca/blob/draft/deploy.sh).

### Manual deployment
To deploy manually, your CDF account must first have access to dbsrv1.cdf.toronto.edu. Then you can build and deploy the static site:

```shell
# Build the static site
rake build

# Deploy by copying the static site to dbsrv1 via rsync
rsync \
  --archive \
  --compress \
  --delete \
  --exclude="/gallery/" \
  --exclude="/w/" \
  --verbose \
  --rsh="ssh -l cssuwww" \
  _site/ \
  g4name@dbsrv1.cdf.toronto.edu:/space/data/www/cssu/htdocs
```

(Where _g4name_ is your actual CDF username)
