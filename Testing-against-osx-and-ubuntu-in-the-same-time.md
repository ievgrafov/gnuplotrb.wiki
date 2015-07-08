#### Intro
To test gem against osx I created 'osx' branch with different travis config and git hook. So now each time I push changes to 'master' they are merged and pushed into 'osx' too and tested against mac os.

#### Hook name:
.git/hooks/pre-push

#### Hook contents:
    current_branch=$(git symbolic-ref HEAD | sed -e 's,.*/\(.*\),\1,')
    if [ "master" == "$current_branch" ]; then
      git checkout osx
      git merge master
      git push
      git checkout master
    fi
    exit 0
