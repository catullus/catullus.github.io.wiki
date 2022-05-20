### Migrating existing .md files from other repos:
1. take the .md file content (but not the R YAML header)
2. blogdown::new_post(title = 'blah')
3. move files from repo_x >> catullus.github.io/content/post/blah
4. If there are figures, there will be two sub-folders
4.a "repo-name-files/figures-gfm" where <repo-name> is generally the name of the markdown file or the GitHub repo
4.b IN THE MARKDOWN FILE, replace the image path with "index_files/figure-html"
4.c IN THE FILE FOLDER, replace the folder names "repo-name-files" & "figures-gfm" with "index_files" & "figure-html" respectively