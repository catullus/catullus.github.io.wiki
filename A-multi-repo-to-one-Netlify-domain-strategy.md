 Some notes on how to keep code, data, and content from individual data projects while serving the outputs (text, viz, tables etc.) to Netlify. 

# Ideal Workflow with R's blogdown and Netlify

1. Have a sick idea
2. Start a GitHub repo
3. Iterate through the project cycle (`ideate` > `gather data` > `clean + transform + enrich` >  `analyze` > `visualize` > `repeat` > `deploy`), applying version control throughout the process
4. Generate Markdown file (.md or .Rmd)
5. Knit
6. Transfer knitted outputs to GitHub user's gh-pages repo for deploying (`catullus.github.io` in my case)
7. Netlify builds and deploys to domain 
8. Hugo displays basic Markdown files in a tasteful theme within a navigable website

## Issues

1. In creating new posts, `blogdown` uses a particular file and folder naming convention. Beyond the post's title name, a new post and folder is always simply named 'index.md' 
2. `knitr` doesn't generate outputs in a way that is `blogdown` friendly to the requirements in point (1).
3. Conversion of names, paths, and content can be a pain if you're frequently iterating through a project. 
4a. Moving the content around is currently annoying, error prone, and manual
4b. The pain above can be alleviated with some GitHub actions that automatically move content between the source repo and the target repo (`username.github.io`)



