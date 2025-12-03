# Recommendations for R Developers

## Introduction

There are useful standards available for developers to adopt but unless you have been pointed in their direction it's not necessarily obvious how they fit together.

This document outlines best practices, generally it is language agnoatic and where specfic languages are used it is specified.

We aim to provide practices which maximise safe and efficient programming patterns and developer experiece (DevX), amoung the methods for achieving this we:
- Prefer consistency over disperate practice, even if individually said practices are advantagous.
- Encourage lobbying for change. Any change is welcome if an adequate debate is made.
- Simplicity carries more weight than efficiency, code is read more than written and transparent intent is more valuable than efficient yet difficult to maintain code.


We defer mostly to existing standards that have been developed by others and provide links to these resources, and highlight deviations, exceptions, and common gotchas.

We also add some advice based upon my experience.

## Structure

### Package-Based Development

It's best to structure your code as R packages; they could be:

- Collections of functions that fit a theme
- Analyses and functions that support them
- A Shiny application
- A Plumber API

Hadley Wickham has written about R packages and how to structure them in the book here:

https://r-pkgs.org/

Further documentation can be found here:

https://cran.r-project.org/doc/manuals/r-devel/R-exts.html

### Modules and file structure
Both a function per file, and multiple functions per file, are acceptable. 
If multiple functions are containted within a file they should be closely related, such as when child functions are used with a wrapper. 
In cases where wrapper and child functions are located together, please use the wrapper as the file name. 
If multiple functions are contained within the same file, they should be intimitally related to that use case, and not used in cases not represented by the file name.

**Good**

```r
# load_file.r
get_file_path <- function() {...}
load_file <- function() {...}
```

```r
# generate_report.r
transform_report_data <- function() {...}
filter_report_data <- function() {...}
generate_report <- function() {...}
```

**Bad**

```r
# generate_report.r
get_file_path <- function() {...}
load_file <- function() {...}
transform_report_data <- function() {...}
filter_report_data <- function() {...}
generate_report <- function() {...}
```
## Abstraction and wrappers
### Abstraction
* Testability
* DRY
* Dynamic use - eg passing a param

### Wrappers

A wrapper is a parent function containing two or more child functions. 
Usually the parent function will be high level and equate to a task or business logic, such as generating a report.
The child functions carry out tasks which are required for this, but not inherently linked. 
For example, aquiring the data for a report is required to build a report, but it is not inhenrently linked to the report.

We 'wrap' functions for several reasons:
* Testing - please see ##Testing for further detail.
* DRY - child functions can often be resued. 

Wrappers should generally serve a larger business or application logic, whislt child functions should be abstracted according to the guidelines above.

Not all functions within a wrapper need be functions, consider not using a function if it does not meet the guidelines in ###Abstractions; an example ofd this is the `message()` call below.

##### Good
```R
get_file_path <- function(file_name) {file.path(here::here(file_name))}

load_file <- function(path) {
    if (!file.exists(file_path)) {stop("File not found.")}
    read.csv(file_path)
}

transform_data <- function(df) {
    df |> 
    dplyr::mutate(foo = "bar")
}

generate_report <- function(file_name, report_name) {

df <- load_file(get_file_path(file_name))

df <- transform_data(df)

message("Building report, almost done!")
rmarkdown::knit(df, report_name)
}

```


##### Bad
```R
generate_report <- function() {

file_path <- file.path(here::here('my_data.csv'))

if (!file.exists(file_path)) {stop("File not found.")}

df <- read.csv(file_path)

df <- df |> 
dplyr::mutate(foo = "bar")

message("Building report, almost done!")

rmarkdown::knit(df, "important_report.rmd")

}
```

The parent wrapper and child functions can be coupled in the same file or stored in seperate files - please see ###Modules and file Structure. 

#### Shiny Apps

When writing Shiny applications I recommend using `golem` standards.
Documentation for the `golem` package can be found here:

https://golemverse.org/packages/golem/

There is far more information on writing Shiny apps with `golem` in the following book:

https://engineering-shiny.org/index.html

### RStudio Projects

If you're using RStudio then you should create a single Project per R package.
A Project will have a file named identically to the project but with the `.Rproj` extension.
Using this will simplify managing, checking and testing your R package.
Find some details below:

https://support.posit.co/hc/en-us/articles/200526207-Using-RStudio-Projects

### Secrets

Passwords, keys, and other secrets should never be hardcoded into the package & never committed to git.
A simple way to manage this is to use `.Renviron` files to store your secrets.
The `.Renviron` file should also be added to your `.gitignore` file to avoid it being committed.
Some information on the `.Renviron` file is included in the link below:

https://support.posit.co/hc/en-us/articles/360047157094-Managing-R-with-Rprofile-Renviron-Rprofile-site-Renviron-site-rsession-conf-and-repos-conf

It's possible (and desirable) to have `.Renviron` files in multiple places.
I recommend having a single `.Renviron` file at the user level to contain personal secrets such as your GitHub PAT & project level `.Renviron` files to manage environment variables for each package separately.
This will avoid any problems with environment variables names clashing (in the example of the same environment variable being used for different values across 2+ projects).

## Readability

There are actions we can take as developers to make our code easier for others & our future selves to read and understand.

### Coding Style

Code should be written to a regular format with easily understandable rules.
The Tidyverse Style Guide serves as a comprehensive foundation for any team coding style:

https://style.tidyverse.org/

#### Useful Patterns

##### Global vars
Global variables useful in that that can make code cleaner. 
This generally occurs when an object:
- Is used in multiple nested locations.
- Is of a size for which the cost of loading X times is non-trvial. 

There are however costs, please consider the below when using a global var.
* Obsurity - the use of global vars, especially in large unabstracted functions, can obsure the origin of object.

Please use the prefix `glb_` when making a global var.

##### Naming
###### Functions

Function names should be descriptive verbs.

**Good**
`transform_car_data()`

**Bad**
`car_data_function()`

Please also follow the patterns below when naming.

* gen: Return from function
EG: `r gen_dev_names <- function() {c("Ben", "James", "Rafi")} `
* get: Obtain from a location
EG: `r get_dev_names <- function() {readLines("dev_names.txt")}`

###### Objects

Please use descriptive nouns for objects, for examples:

**Good**
`cars_df <- mtcars`

**bad**
`df <- mtcars`


##### Control flow

Where possible, please use a control flow which balences clarity and efficiency of evaluation.
An early return is often a simple method to acheive this.

**Good**

Both switch and `dplyr::case_when` are acceptable.
```r
switch(
    x,
    "foo" ~ ...,
    "bar" ~ ...,
    "baz" ~ ...,
)
```
If + Early return is a useful pattern for when...

```r
if (x != "foo") {
    return(...)
}

if (x != "bar") {
    return(...)
}

if (x != "baz") {
    return(...)
}

```

**Bad**

Nested statements quickly become difficult to read and are, frankly, ugly.
```r
if (x == "foo") {
...
} else {
    if (x == "bar") {
    ...
    } else {
        if (x == "baz") {
            ...
        }
    }
}
```

### Reprex
When reporting a bug in code, please endevour to:
- Use Github permalink or code snippets, please only use screenshots where other options are not available.
- Provide a reproduable example if possible.

This is a useful practice for the following reasons:
- It allows others to work on your code and help identify problems.
- It reduces the problem to the bare minimum, stripping out potential complications.
- It allows the problem to be pushed to VC, such that the solution can be shared for future users.

#### Recreating data
[R]
A useful tool in providing reproducable examples is the `dput` function.

##### Example
In the following snippet, an error occurs when using the `dplyr::filter` function. 
This gives an *example*.

```r
mtcars |> 
     dplyr::filter(.data$Petal.Length > 5)

# Error in `dplyr::filter()`:
# ℹ In argument:
#   `.data$Petal.Length > 5`.
# Caused by error in `.data$Petal.Length`:
# ! Column `Petal.Length` not
#   found in `.data`.
```

A *reproducable example* would be as follows.

```r
dat <-
    structure(
        list(
            c(21, 21, 22.8, 21.4, 18.7, 18.1), 
            c(6, 6, 4, 6, 8, 6), 
            c(160, 160, 108, 258, 360, 225), 
            c(110, 110, 93, 110, 175, 105), 
            c(3.9, 3.9, 3.85, 3.08, 3.15, 2.76), 
            c(2.62, 2.875, 2.32, 3.215, 3.44, 3.46), 
            c(16.46, 17.02, 18.61, 19.44, 17.02, 20.22), 
            c(0, 0, 1, 1, 0, 1), 
            c(1, 1, 1, 0, 0, 0), 
            c(4, 4, 4, 3, 3, 3), 
            c(4, 4, 1, 1, 2, 1)
        ), 
        names = 
            c("mpg", "cyl", "disp", "hp", "drat", "wt", "qsec", "vs", "am", "gear", "carb"), 
        row.names = 
        c("Mazda RX4", "Mazda RX4 Wag", "Datsun 710", "Hornet 4 Drive", "Hornet Sportabout", "Valiant"), 
        class = "data.frame"
    )

mtcars |> 
     dplyr::filter(.data$Petal.Length > 5)
```

The contents of `stucture` above can be obtained using the following:

```r
dput(head(mtcars), control = c("keepNA", "keepInteger", "showAttributes"))
```
Note the use of the `control` arguement to provide a more readable output. 

### Referring to Functions from Other Packages

All of the packages linked to functions that are called directly in the code should be listed in the `DESCRIPTION` file.
The `library` function should almost **never** be called in an R package (excluding in some cases in Rmarkdown documents).
Those functions should then (nearly) always be called with the following format:

`package_name::function_name`

There are 3 reasons for this:

- It improves comprehension of the code because the function is always called with it's package name next to it
- There will never be any confusion over 2+ functions with the same name from different packages
- There is no need to use the `@importFrom` tag in the `roxygen2` documentation

There are some exceptions to the rule:

- Functions from `base` R should just call `function_name` and not `base::function_name`
- The `.data` pronoun from Tidyverse should always be added with the `@importFrom` tag
- If a function needs to be optimized for performance then importing functions with `@importFrom` tag is permissible

### Documentation

'Documentation should explain why, your code should explain what and how.' - A wise person

Please use meaningful documentation, the minimum expected is described below.

- Description: This should explain why a function is being used (such as the reason for creating), particular conditions for use.
- Parameters 
- Return

[R]
Please use ROxyGen

Documentation for documentation can be found here:

https://roxygen2.r-lib.org/


[Python]
Please use Docstrings

## Performance

### Use Native Pipes

Since R version 4.1 the native R pipe `|>` has been available.
If it is possible I would recommend using version 4.1 or higher to take advantage of the new pipe.
The new pipe has a speed improvement over the `magrittr` pipe `%>%`.

## Managing Change

### Version Control

I recommend using Git to keep track of the versions of your code.
It's possible to use a monorepo-style format where many packages are kept in one single git repository.
However, a difficulty with this is that it's not simple to then load those packages into R from GitHub or similar.
I recommend one R package per git repository as it's then a simple matter to load the package in with `renv`.

If you are using Posit the top right panel contains a tab that assists in running simple git commands.
It's useful for simple commit, revert, pull and push but it's not sufficient for all circumstances.
Some knowledge of the git command line commands will still be necessary.

### Version Numbers

There is information on how to use version numbers meaningfully in the R Packages book by Hadley Wickham but an outline of Semantic Versioning can be found here:

https://semver.org/

### Package Dependencies

Use `renv` to manage your dependencies on R packages.
This allows the use of multiple versions of the same packages across different projects.
Find information about `renv` here:

https://rstudio.github.io/renv/

I recommend ignoring the current package (the package the `renv` is managing dependencies for) by setting `renv::settings$ignore.packages("your_package_name")`.
This can avoid problems where `renv` fails because it tries to find the current package from CRAN or other external source.
Information on the setting can be found here:

https://rstudio.github.io/renv/reference/settings.html#ignored-packages

## Testing

Testing is the art of programatically ensuring code changes do not cause unintended effect.
There are several types

#### Unit
Please use the package `testthat` for unit tests.

Please aim to identify changes to the code you have written which would break its initial purpose, with thought for how other functions may use your function.
In other words, does this function still do what it was intended to do.
Small and specfic functions are generally easier to test, consider the snippet below.

[R]
```r
data.frame(foo = c(1, 2, 3), bar = c(4, 5, 6), baz = c(7, 8, 9)) |>
    dplyr::mutate(baz = .data$foo + .data$baz)|>
    dplyr::select("bar", "baz") |>
    dplyr::filter(.data$bar => 4) 
```

It is difficult to check if the calculation `.data$foo + .data$baz` is correct because of the removal of data in the `select` and `filter`. 
Whilst it is not impossible, the increased difficulty increases the potential for mistakes.
It is important to remember that others less versed in the subject matter may work with your code, and errors immediately obvious to yourself, may not be for others.

If a test is not simple, consider breaking your function up.

When changing a function, please ensure original tests pass and consult the original author if they do not. 
When adding code, please add your own tests to cover additional scope - this is the contributors responsibility.

Documentation can be found [here](https://testthat.r-lib.org/)


#### Regression / Application
These tests aim to confirm that code solves business logic, for example, is a model correct.

#### UI

[R]
Please use `shinytest2`.
Documentation can be found [here](https://rstudio.github.io/shinytest2/).



## Smoke tests/Check

[R]
Please use `devtools::check()`.

### Data Validation

When writing code to transform data you may want to consider adding data validation rules to ensure the output matches your expectations.
For example, if you wrote an Rmarkdown document that runs on a schedule & updates a file, you could check the transformed data before writing / saving.
There is a package called `validate` that allows the simple creation of rules.
A book explaining how to use the package can be found here:

https://cran.r-project.org/web/packages/validate/vignettes/cookbook.html

## Observability
Please use log levels which are suitable for the message. 

The production level threshold will usually be set to `WARNING`

In R these are:
`INFO`
`DEBUG`
`WARNING`
`ERROR`

Note that an `ERROR` level message in R will stop the runtime.

`INFO` - A message that will inform the developer of regular activty, for example a user logging in or running a report. 
Often INFO level messages will be those used in user analytics.
`DEBUG` - A message which can be used by developer to identify app flow during developement. 
If you start to type `print('here')`, you probably want `logger::debug`
`WARNING` - A message which indicates a flow which may lead to either an error or a incorrect user experience.
For example, a memory threshold is breached, or a data upload containing column names but now row data.
`ERROR` - A message which indicates an error has, or is imminant. 
For example, if a 3rd party package requires a specific data format but does not raise helpful error messages. A control flow which raises an explcit `ERROR` may be helpful. 


## Environments

[Python]
We ask you use one of the following for environement management.
- venv
- UV
- Conda/Anaconda

Note that Conda/Anaconda are ill compatible with venv and UV, as the former serves installs from the private (but entirely legitimate) 'anaconda.org', and the latter 'pypi.org'.

### Use cases
venv is the suggested tooling for:
- Scripts and very small projects
- Software/Engineering focused projects
- User engages in a range of projects

UV is recommeneded for:
- Medium + projects
- Packages
- Anything distributed outside of company
- Software/Engineering focused projects
- User engages in a range of projects

Conda is recommended for:
- Science focused projects
- Conda is the existing manager
- User engages in few projects

When assessng project size, consider the number of dependencies. 
The environment manager will directly affect the speed of installing dependencies.

#### Conda
Conda attenmpts to solve the problem of compilation of none Python software by distributing bineries, which include all required software, this makes the tooling particularly helpful for science based projects with academicly produced software.
This provides a smooth install experience at the cost of a lack of control over dependency libraries (bwecause of a global environment) - especially problematic if multiple versions are required, and speed.

Additional notes on Conda:
- Conda does not respect namespace in packages, thus care should be taken to specify dependency via url in README.


## Of War and War (Terraform)
### Code organisation
#### Resources
Please organise use `modules` for any code which is resusable, please consider future use cases.
Please organise code by business unit > resource, for example:

super_client_service.tf
```hcl
# IAM
resource "aws_iam_role" "client_role"
# Compute
resource "aws_ec2_instance" "client_ec2"
```

event_driver.tf
```
# IAM
resource "aws_iam_role" "event_role"
# Events
resource "aws_eventbridge_rule" "client_rule"
```


#### Variables
Please use Alphanumeric ordering for variables in both varibles.tf files, and in tfvars/.
For example:
```hcl 
variable "client" {
  description = "The client name"
  type        = string
}

variable "route_table" {
  description = "The public route table"
  type        = string
}

variable "subnet_number" {
  description = "A number to split the subnet CIDR range"
  type        = number
}
```

Please order IP's numerically:
EG:
```
      allowed_ip = [
        "51.40.191.227/32",
        "135.226.166.0/23",
        "139.226.168.0/23",
        "147.117.142.0/23"
      ]
```
