Welcome to the Book wiki!

No being sure what GitIgnore "GitBook" default file would do, I tried it, but am not using it for now in case it results in GitBook files being ignored (which seems entirely plausible).  To look into the result of using the default later, the content is duplicated below:

# Node rules:
## Grunt intermediate storage (http://gruntjs.com/creating-plugins#storing-task-files)
.grunt

## Dependency directory
## Commenting this out is preferred by some people, see
## https://docs.npmjs.com/misc/faq#should-i-check-my-node_modules-folder-into-git
node_modules

# Book build output
_book

# eBook build output
*.epub
*.mobi
*.pdf