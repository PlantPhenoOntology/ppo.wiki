# Ontology development

## Overview

PPO classes are defined in a set of CSV files in the directory `src/`, with names that match `src/*definitions.csv`.  Each file contains a table of PPO classes, where each row in the table contains the information needed to define a single PPO class.  These CSV files are, effectively, the "source code" that is used to compile the complete PPO.  The file `src/ppo-base.owl` contains the "base" PPO ontology, which is simply an empty ontology except for all imports from external ontologies.


## The format of the source CSV files

The format of the source CSV files is fully described in the [ontobuilder documentation](https://github.com/stuckyb/ontobuilder/wiki/Ontology-development).

