To run iMuSE and iMuSE-server locally using docker:


### The data directory
Create a directory on your computer called `obj`. 
This is where iMuSE-server will look for data.
Run `pwd` in this directory and make note of the absolute path.

### The docker-compose file
Download the docker-compose file located [here](https://gist.github.com/keller-mark/fa0b7c892d7b56438a175dbd999bdfb4) using the following command:
```
wget -O docker-compose.yml https://gist.githubusercontent.com/keller-mark/fa0b7c892d7b56438a175dbd999bdfb4/raw/b7a21545e549d28cc8b0dd3875887aea033b4b88/docker-compose.yml
```

Update the `docker-compose.yml` file you have just downloaded:
change the backend -> volumes path to the absolute path of your `obj` directory.
```
version: '2'
services:
  frontend:
    depends_on:
    - backend
    image: lrgr/imuse:latest
    ports:
    - "8000:80"
  backend:
    image: lrgr/imuse-server:latest
    ports:
    - "8100:80"
    volumes:
    - /path/to/your/obj:/obj    <--------- UPDATE
```

### Adding signatures
Note: The file paths referred to in this section are relative to `mutation-signature-explorer-server` subfolder.

Signatures can be added manually by appending them as rows in the appropriate signatures files in [/app/data/sigs](https://github.com/lrgr/mutation-signature-explorer-server/tree/master/app/data/sigs).
Associated metadata must be added to the corresponding signature metadata file.

For example to add one single-base-substitution signature (SBS_96 categorization), one row would be added to the [/app/data/sigs/SBS_96_signatures.tsv](https://github.com/lrgr/mutation-signature-explorer-server/blob/master/app/data/sigs/SBS_96_signatures.tsv) with the signature itself (and providing a name in the `name` column).
Then, in the [/app/data/sigs/SBS_96_signatures_meta.tsv](https://github.com/lrgr/mutation-signature-explorer-server/blob/master/app/data/sigs/SBS_96_signatures_meta.tsv) file, metadata must be added in a new row (using the same `name` value from the signatures file).

### Adding data
Mutation data (counts and extended mutation table formats), clinical data, and sample data must be reflected in the [/app/data/meta.tsv](https://github.com/lrgr/mutation-signature-explorer-server/blob/master/app/data/meta.tsv) file.

This data can be added by placing the files in your `obj` directory. 
All paths in the `meta.tsv` file are relative to this `obj` directory.

Add one row for each cohort of samples.
The column `path_genes` is optional.

Note: If a data file in this `meta.tsv` is not found upon startup of the docker container, the startup script will assume it needs to download the file from the UMIACS object store.


