Master branch is considered to be the branch from which you start deployment.  

1. Checkout gh-pages branch using this command.   
`git checkout gh-pages`.   

2. Take latest changes from master branch with this command.  
`git merge master`.   

3. After successful merge. build the angular project.  
`ng build --base-href "https://bharathkumarchowdary.github.io/engg-calc/"`.  

4. After successful build deploy with this command.   
`npx angular-cli-ghpages --dir=dist/engg-calc/ --branch=gh-pages`.  

