# Практическое задание 9. Git

Автор: Епанчинцев Матвей

## Начальная настройка

Установил GIT, настроил имя, почту и редактор

### Оценка 3

### 1. Использую git status, чтобы узнать, на какой ветке я нахожусь.

![git status](img/9lab1.png)

### 2. Как выглядит git log?
git log отображает коммит с README

![git status](img/9lab2.png)

### 3. Создам файл sort.c и вставлю туда код функции любой сортировки (только ф-ия сортировки)

![git status](img/9lab3.png)
![git status](img/9lab33.png)

### 4. Как сейчас выглядит вывод git status?
Был изменен README
Файлы img и sort помечены неотслеживающимися

![git status](img/9lab4.png)

### 5. Добавлю файл в область stage (add)

![git status](img/9lab5.png)

### 6. Как сейчас выглядит git status?
После добавления файла sort.c в область stage он стал отображаться как новый файл

![git status](img/9lab6.png)

### 7. Закоммичу файл в репозиторий

![git status](img/9lab7.png)

### 8. Как сейчас выглядит git status?
Теперь ветка опережает "origin/main" на 1 коммит

![git status](img/9lab8.png)

### 9. Добавлю комментарий с любым текстом в этот же файл

![git status](img/9lab9.png)

### 10. Как сейчас выглядит git status?
Файл sort.c теперь отображается в измененных файлах
 
![git status](img/9lab10.png)

### 11. Добавлю (add) изменение файла

![git status](img/9lab11.png)

### 12. Как сейчас выглядит git status?
Файл sort.c отображается в изменениях, которые будут внесены в следующий коммит

![git status](img/9lab12.png)

### 13. Изменю файл еще раз (можно добавить еще комментарий или убрать старый)

![git status](img/9lab13.png)

### 14. Сделаю коммит

![git status](img/9lab14.png)

### 15. Как сейчас выглядит status? Журнал (log)?
Теперь ветка опережает "origin/main" на 2 коммита
Файл sort.c по-прежнему остается в измененных

![git status](img/9lab15.png)

### 16. Добавьте в stage и закоммитьте последнее изменение
Теперь ветка опережает "origin/main" на 3 коммита

![git status](img/9lab16.png)

### 17. Запушим на удаленный репо (git push)

![git status](img/9lab17.png)

### Ветки

### 1. Используйте git branch mybranch (или git checkout -b mybranch), чтобы создать новую ветку с именем mybranch

![git status](img/9br1.png)

### 2. Снова использую git branch, чтобы увидеть новую созданную ветку

![git status](img/9br2.png)

### 3. Использую git switch mybranch (или git checkout mybranch), чтобы переключиться на новую ветку
### 4. Как изменяется вывод git status при переключении между master и новой веткой, которую вы создали?
Для main git пишет, что ветка соответствует origin/main, у mybranch такой строки нет

![git status](img/9br3and4.png)

### 5. Убеждаюсь, что вы находитесь на своей ветке mybranch, прежде чемпродолжить

![git status](img/9br4.png)

### 6. Создам файл с именем file1.txt и своим именем

![git status](img/9br6.png)

### 7. Добавлю файл и закоммичу это изменение

![git status](img/9br7.png)

### 8. Используйте git log --oneline --graph, чтобы увидеть, что ветка указывает на новый коммит

![git status](img/9br8.png)

### 9. Вернусь к ветке с именем master

![git status](img/9br9.png)


### 10. Использую git log --oneline --graph, что изменилось?
Нового коммитабольше нет, т.к. main еще не знает о file1.txt

![git status](img/9br10.png)

### 11. Создам новый файл с именем file2.txt и закоммичу его

![git status](img/9br11.png)

### 12. Использую git log --oneline --graph --all, чтобы увидеть, что ветка указывает на новый коммит, и что теперь у двух веток разные коммиты

![git status](img/9br12.png)

### 13. Переключусь на ветку mybranch

![git status](img/9br13.png)

### 14. file2.txt пропал

![git status](img/9br14.png)

### 15.Использую git diff mybranch master, чтобы увидеть разницу междудвумя ветками

![git status](img/9br15.png)

### 16. Добавить текстовый документ со скриншотами в ветку mybranch. Закоммитить и запушить на удаленный репо ветку mybranch (git push -u origin mybranch)

![git status](img/9br16.png)

### 17. Убедиться, что в github.com две ветки master и mybranch. Не забыть запушить изменения master ветки в master

![git status](img/9br17.png)
