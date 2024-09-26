
**Type :** Desktop application |
**OS :** Windows 10 and above |
**Framework and language:** Avalonia, C# 

***
# General architecture idea

* Backend is a lib and or collection of libs.
* Frontend is a software that uses those backend.
* Program is a desktop app 
* Program is organized into a hierarchy
  - Sound inventory selection and phonology --> at the bottom
  - Phonotactics, syntax, grammar... --> all the way up
  - The user is guided through that process in that rough order
  - Stages can be (re)done out of order, with all the other steps adjusting to accomodate changes.
* We will use a data-tree system, where we apply rules to objects in a tree-like pattern, with rules applying on-top of other rules, branching off of each other, to represent the structure in how rules apply to the language.  Computing the tree results in the final object. (to explain better with schema later)

# Features

* Should have fully integrated tools for all stages of language creation
* Should have a good export system for easy language showcasing
* Could have a system for designing and applying/exporting custom writing systems for languages
* Could have language evolution tools to help users create language families, dialects, and other variations on existing languages
* Should have Syntax trees that visually and intuitively show the application of all the rules the user has defined for their language.
* Could have Pronounciation and audio support, allowing people to listen to sounds, words, and sentences in their language.
* Could have Automatic translation and glossing, at least partially
* Should have cultural context and historical embedding options that let users attach text, explanations, and notes to various words, rules, and other objects.