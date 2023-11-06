## Learning goals:

* Learn how to do basic manipulations of text and tabular files
* Learn how to build simple pipelines in Unix


## Slides and Notes

* [Unix: Overview](https://github.com/Bio724D/Bio724D_2023_2024/raw/main/slides/slides_unix_philosophy/slides-unix-philosophy.pdf)

## Data

* [saccharomyces_cerevisiae_R64-4-1_20230830_trimmed.gff.gz](https://github.com/Bio724D/Bio724D_2023_2024/raw/main/data/saccharomyces_cerevisiae_R64-4-1_20230830_trimmed.gff.gz)
   * Download this file to your VM using `wget` and then unzip it with: 

     ```gunzip saccharomyces_cerevisiae_R64-4-1_20230830_trimmed.gff.gz```

   * You might want to create a "soft-link" with a shorter name like so:

     ```ln -s saccharomyces_cerevisiae_R64-4-1_20230830_trimmed.gff ~/yeast.gff```

* [Data for Problem set 09](https://github.com/Bio724D/Bio724D_2023_2024/raw/main/data/Data%20for%20HW.txt)

## Readings

#### Minimum required reading before class

* Introduction to the Unix shell by Software Carpentry: https://swcarpentry.github.io/shell-novice/, 
   * "Episodes" 3 and 4
* Computing Skills for Biologists: Section 1.6


#### Having completed the minimum required reading, you should understand:

* How to extract columns or lines from tabular data files
* How to sort and count occurrences of strings
* How to use pipes and redirection


#### Additional readings and viewing (helpful for the problem set):

* Different Types of Switches and the history: http://catb.org/esr/writings/taoup/html/ch10s05.html
* [Unix Core Utilities cheat sheet](https://github.com/Bio724/Bio724-Lecture-Notes/blob/main/lecture-filesystems-terminals-unix/unix-coreutils.md)
* This website helps you parse lines of code. Give it a try. [expansionshell.com](https://explainshell.com/)



## Problem Set

* [Problem Set 09](https://bio724d.github.io/Bio724D_2023_2024/Problem%20Set%2009.html), due 12 November 2023
   * Please use the [ProblemSet_template.qmd](https://github.com/Bio724D/Bio724D_2023_2024/raw/main/templates/ProblemSet_template.qmd).
