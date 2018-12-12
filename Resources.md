A collection of resources consulted throughout the development of the coding style mining project.

## General Information & Statistics
1. [GitHub Octoverse](https://octoverse.github.com/): General usage information about GitHub in the current year
2. [GitHut](http://githut.info/): Interactive graphs about languages used on GitHub
3. [TIOBE Index](https://www.tiobe.com/tiobe-index/): In-depth analysis and history of top languages used worldwide

## Data Analysis & Visualization
1. http://sideeffect.kr/popularconvention 
2. https://goo.gl/WNRD8X
3. [Spotify's Chartify API](https://github.com/spotify/chartify)
4. [Bokeh](http://bokeh.pydata.org/en/latest/)
5. [D3.js](https://d3js.org): JavaScript library for manipulating documents based on data. Uses HTML, SVG, and CSS
6. [Plotly.js](https://plot.ly/javascript/): JavaScript library

## Style Guides
- Java
  1. [Java Style Guide by Oracle](https://www.oracle.com/technetwork/java/codeconvtoc-136057.html): Archived official Java style guide from Oracle. Last updated 1999/04/20 and no longer actively maintained.
  2. [Java Style Guide by Google](https://google.github.io/styleguide/javaguide.html): It is very similar to Oracle style guide but actively maintained by Google.
- Python
  1. [Style Guide for Python Code](https://www.python.org/dev/peps/pep-0008/): Official PEP 8 style guide from the Python Software Foundation
  2. [Google Python Style Guide](https://github.com/google/styleguide/blob/gh-pages/pyguide.md): Very similar to PEP 8 style guide but actively maintained by Google.

## GitHub Projects
A few of the GitHub repositories used for testing purposes.
- Java
  1. [Spring Boot](https://github.com/spring-projects/spring-boot) 
  2. [Elastic Search](https://github.com/elastic/elasticsearch)
  3. [Spring Framework](https://github.com/spring-projects/spring-framework)
  4. [Netty](https://github.com/netty/netty)
  5. [jMonkey Engine](https://github.com/jMonkeyEngine/jmonkeyengine)
  6. [Terasology](https://github.com/MovingBlocks/Terasology)
  7. [Brigadier](https://github.com/Mojang/brigadier)
- Python
  1. [Django](https://github.com/django/django)
  2. [Harry Potter Universe](https://github.com/zotroneneis/harry_potter_universe)
  3. [TensorFlow](https://github.com/tensorflow/tensorflow)
  4. [PyTorch](https://github.com/pytorch/pytorch)
  5. [Home Assistant](https://github.com/home-assistant/home-assistant)

## Parsing
Our code style mining project is written in Java and Python and mines projects in both languages. This section is sorted by target languages.
- [Parsing Any Language in Java in 5 Minutes](https://tomassetti.me/parsing-any-language-in-java-in-5-minutes-using-antlr-for-example-python/): Federico Tomassetti's walkthrough, using Python 3 as an example
- Java
  1. [Parsing in Java](https://tomassetti.me/parsing-in-java/): Gabriele Tomassetti's collection of tools and libraries
  2. [JavaParser](http://javaparser.org/)
     * Note from [Bruno da Silva](https://github.com/bcdasilv):
       > Not useful for tracking whitespaces and brace positions. But parse libraries might be useful for capturing other style aspects such as naming conventions.
  3. [Roaster](https://github.com/forge/roaster): A Java Parser library that allows easy parsing and formatting of Java source files
     * Note from [Bruno da Silva](https://github.com/bcdasilv):
       > Very similar to JavaParser but with a slightly different API.
- Python
  1. [Parsing in Python](https://tomassetti.me/parsing-in-python/): Gabriele Tomassetti's collection of tools and libraries

## Git APIs & Libraries
1. [GitHub Java API (org.eclipse.egit.github.core)](https://github.com/eclipse/egit-github/tree/master/org.eclipse.egit.github.core): Listed as a third-party library on the [GitHub Developer API v3 site](https://developer.github.com/v3/libraries/).
2. [GitHub API for Java (org.kohsuke.github)](http://github-api.kohsuke.org/): Listed as a third-party library on the [GitHub Developer API v3 site](https://developer.github.com/v3/libraries/).
3. [JGit](http://www.eclipse.org/jgit/): The Eclipse Java library for Git version control
4. [Pydriller](https://github.com/ishepard/pydriller): Python framework to analyze Git repositories

## Tutorials
1. [Open Science MOOC](https://github.com/OpenScienceMOOC/Module-5-Open-Research-Software-and-Open-Source/tree/master/content_development): Introduction to GitHub repositories