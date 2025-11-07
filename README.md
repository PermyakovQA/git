# ❗ git

## Git - популярная система контроля версий, которая упрощает управление кодом. GitHub делает работу с Git удобнее и помогает в командной разработке 🤝

Я хочу поделиться несколькими git-командами, которые мне доводилось использовать для оформления своего портфолио :arrow_down:

## Навигация
- [Создание, клонирование, отправка и извлечение репозиториев](#task-1)
- [Создание, добавление удаленных репозиториев](#task-2)

## Task 1

##### Создание, клонирование, отправка и извлечение репозиториев
```git
git init PermyakovQA                                          #Создайте свой репозиторий с таким же именем, как ваше имя пользователя
git clone git@github.com:PermyakovQA/PermyakovQA.git          #Клонирование своего репозитория на компьютер в отдельную папку
git clone git@github.com:testrusau/testrusau.git              #Клонирование github.com/testrusau/testrusau на компьютер в отдельную папку
cd testrusau
git push git@github.com:PermyakovQA/testrusau.git main:main   #Перенос данных из репозитория testrusau в свой собственный
git commit -m "Update personal information in README"         #Обновление данных в Readme.md и синхронизация изменений с GitHub.
git push origin main
git status                                                    #Показывает текущее состояние рабочей директории
```
## Task 2

##### Создание, добавление удаленных репозиториев
```git
git init CV                                                        #Создание отдельного репозитория
git remote -v                                                      #Просмотр текущих удалённых репозиториев
git remote add CV https://github.com/PermyakovQA/CV.git            #Добавление удаленного репозитория
git remote set-url CV https://github.com/PermyakovQA/resume.git    #Изменение URL существующего удалённого репозитория
git remote rename git main                                         #Переименования удалённого репозитория
git remote show git                                                #Просмотр подробной информации
```
