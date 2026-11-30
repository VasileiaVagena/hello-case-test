# Upper/lower case demo pipeline

  A small Nextflow pipeline for testing. It takes a text file and makes two copies: one in UPPERCASE and one in lowercase.

  ## Run
  Run it in Seqera from the Launchpad. Set these parameters in the launch form:

  | Parameter  | Default          | Description              |
  |------------|------------------|--------------------------|
  | `--input`  | `data/hello.txt` | Text file to convert     |
  | `--outdir` | `results`        | Folder for the results   |


  ## Output

  ```
  results/
  ├── uppercase/UPPER-hello.txt
  └── lowercase/LOWER-hello.txt
  ```

  Example: `Hello World` → `HELLO WORLD` and `hello world`.
