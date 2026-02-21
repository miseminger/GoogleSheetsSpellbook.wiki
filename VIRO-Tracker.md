To use the VIRO Tracker, first fetch the list of all terms in [VIRO](https://github.com/cidgoh/PathogenVariantOntology/tree/main) using ROBOT:

`sudo sh run.sh robot export --input pathogenannotation-edit.owl --header "ID|LABEL|SYNONYMS|SubClass Of|SubClasses|TYPE" --export viro_terms.csv`

