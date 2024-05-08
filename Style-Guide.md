# Style guide

Most of the recommendations described in this article are taken directly from the Julia
language guidelines and community conventions

## Scripts

### Module scripts

`.jl` files which contain `module` declarations

* Style: CamelCase
* Exemples: StochasticProcess.jl

### General scripts

General `.jl` files containing assorted functions

* Style: snake-case
* Exemples: seasonal-naive.jl

## Functions, classes and variables

### General functions and methods

* Style: snake_case
* Exemples: build_system, write_simulation_results

### Internal or specific use functions

Not necessarily functions not meant to be seen by the user, but also ones that serve as
abstractions inside other function(s)

* Style: __snake_case
* Examples: __extract_variable, __check_out_dir

### Inplace modification functions

Functions that have no return value but modify inplace its first argument

* Style: snake_case!
* Exemples: add_uncertainty!, add_state_variables!, __increase_dataframe!

### Function arguments

* Style: snake_case
* Exemples: model, n_stages

### Classes

* Style: CamelCase
* Exemple: AbstractStochasticProcess, AutoRegressive, PeriodicAutoRegressive

### Variables

* Style: snake_case
* Exemples: df, initial_season