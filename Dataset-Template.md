
All treemap data much follow this organization:

 - Code Layout
   - README.md
   - LICENSE.md
   - Rakefile
 - Github Releases
   - Latest release of the code.

## Code Layout
### README.md

This file double's as the main web footprint on treemap.org so it will also be rendered as a web page. As such it is important that it have a good UI output. (This might change in the future and we may have a folder called webpage which will be called for the actual rendering).

### LICENSE.md

The LICENSE.

### Rakefile

It should have the following tasks:

 - build: Build an applicable sql file which can be used.
 - release: Build a release and tag it on Github with the appropriate data.

## Github Releases

 - Releases should have a timestamp as the method by which they are released. `YYYY-MM-DD-repo_name.sql`


## Template

- [ ] Description for Product
- [ ] Image for product
- [ ] Readme for download
- [ ] Backup new sql to s3
- [ ] Price things based on time spent
- [ ] Examples to be used
- [ ] Test importing into PSQL 9.0, 9.1, 9.2, 9.3, 9.4
  - [ ] Make sure queries work correctly
