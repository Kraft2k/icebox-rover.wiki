

git init

git status

git add <file>

git add .

git config --global user.email "kraft2k@yandex.ru"

git config --global user.name "User Name"

git commit -m "first commit"

git branch -M main

git remote add origin https://github.com/Kraft2k/icebox-rover.git

git push -u origin main


### Refactoring code

git add .

git commit -m "New commit"

git push


## Игнорировать все файлы в папке logs, но оставить саму папку:

.gitignore

logs/*

## Важные шаги после создания .gitignore:
## Если папка logs уже отслеживается Git:

### Удалить папку из индекса Git, но оставить локально
git rm -r --cached logs/

### Добавить изменения в коммит
git add .
git commit -m "Исключил папку logs из отслеживания"


