 1. Install git lfs https://git-lfs.github.com/
 1. Create a new repository in Github (Note: without .gitignore)
 2. Terminal 
```
cd <project-file-path>
git init
git lfs install
```
 3. In the folder window Command + F (find file size > 100 MB)
[[images/Screen Shot 2020-01-23 at 2.07.45 PM.png]]
 4. Terminal
```
git lfs track "*.mp4"(all the extensions)
git add .gitattributes
git add --all
git commit -m "Init"
git remote add origin <gitrepository-url>
git push -u origin master
```