…or create a new repository on the command line
echo "# ems" >> README.md
git init
git add README.md

git config --global user.email "dugersuren@gmail.com"
git config --global user.name "Dugersuren"


git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/bdugersuren/ems.git
git push -u origin main


…or push an existing repository from the command line
git remote add origin https://github.com/bdugersuren/ems.git
git branch -M main
git push -u origin main