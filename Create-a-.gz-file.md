# Function to create a .gz file

## Why
This function is necessary if you want to compress the data.

Usually we compress the ttl file. But if you want to debug the file it is not zipped.

! In any case make sure to put the right file extension in the markdown file in the dataset folder in [judaicalink-site](https://github.com/judaicalink/judaicalink-site/tree/master/content/datasets).

See gist: [gist](https://gist.github.com/bsesic/507d907d9bfb035754b901b05024b9d9)

`def compress_ttl(file_name):

    """

    Compress the ttl file.

    returns: compressed ttl file.

    """

    # compress the ttl file

    try:

        with open(file_name, 'rb') as f_in:

            with gzip.open(file_name + '.gz', 'wb') as f_out:

                shutil.copyfileobj(f_in, f_out)

    except Exception as e:

        print("Could not compress file. Error: ", e)
`