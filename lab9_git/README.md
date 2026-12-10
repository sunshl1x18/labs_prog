# Лабораторная работа 9. Git

Репозиторий: https://github.com/sunshl1x18/labs_prog

Папка лабораторной: `lab9_git`

---
# Оценка 3

## Файлы, индекс (stage) и коммиты

### 1. Используйте git status, чтобы узнать, на какой ветке вы находитесь

![step 1](img/3_1.png) 

### 2. Как выглядит git log?

![step 2](img/3_2.png)

### 3. Создайте файл sort.c и вставьте туда код функции любой сортировки

![step 3](img/3_3.png)

### 4. Как сейчас выглядит вывод git status?

Команда: `git status`

Файл `sort.c` находится в разделе **Untracked files**: он есть в папке, но Git за ним ещё не следит.

### 5. Добавьте файл в область stage (add)

Команда: `git add sort.c`

### 6. Как сейчас выглядит git status?

![step 6](img/3_6.png)

### 7. Закоммитить файл в репозиторий

![step 7](img/3_7.png)

### 8. Как сейчас выглядит git status?

![step 8](img/3_8.png)

### 9. Добавить комментарий с любым текстом в этот же файл

![step 9](img/3_9.png)

### 10. Как сейчас выглядит git status?

![step 10](img/3_10.png)

### 11. Добавьте (add) изменение файла

![step 11](img/3_11.png)

### 12. Как сейчас выглядит git status?

![step 12](img/3_12.png)

Выводит `nothing to commit, working tree clean`.

### 13. Измените файл ещё раз

![step 13](img/3_13.png)

Изменяем файл(удаляем комментарий).

### 14. Сделайте коммит

![step 14](img/3_14.png)

### 15. Как сейчас выглядит status? Журнал (log)?

![step 15](img/3_151.png)

![step 15](img/3_15.png)

Из-за того, что не делали `git add`, коммит не фиксирует второе изменение, оно остается в `Changes not staged`. В журнале отражаются все сохранения.

### 16. Добавьте в stage и закоммитьте последнее изменение

![step 16](img/3_16.png)

### 17. Запушим на удалённый репо (git push)

Команда: `git push`

## Ветки

### 1. Создайте новую ветку mybranch

![branch 1](img/3.1_1.png)

### 2. Снова используйте git branch, чтобы увидеть новую ветку

![branch 2](img/3.1_2.png)

### 3. Переключитесь на новую ветку

Команда: `git switch mybranch`

### 4. Как изменяется вывод git status при переключении между master и новой веткой? 

![branch 4](img/3.1_4.png)

![branch 4](img/3.1_4(2).png)

### 5. Убедитесь, что вы находитесь на своей ветке mybranch

Команда: `git status`

### 6. Создайте файл с именем file1.txt и своим именем

![branch 6](img/3.1_6.png)

### 7. Добавьте файл и закоммитьте это изменение 

![branch 7](img/3.1_7.png)

### 8. Используйте git log --oneline --graph, чтобы увидеть, что ветка указывает на новый коммит

![branch 8](img/3.1_8.png)

### 9. Вернитесь к ветке master

![branch 9](img/3.1_9.png)

### 10. Используйте git log --oneline --graph, что изменилось?

![branch 10](img/3.1_10.png)

### 11. Создайте новый файл file2.txt и закоммитьте его

![branch 11](img/3.1_11.png)

### 12. Используйте git log --oneline --graph --all

![branch 12](img/3.1_12.png)

### 13. Переключитесь на вашу ветку mybranch 

![branch 13](img/3.1_13.png)

### 14. Наш file2.txt пропа

![branch 14](img/3.1_14.png)

### 15. Используйте git diff mybranch master, чтобы увидеть разницу между двумя ветками 

![branch 15](img/3.1_15.png)

### 16. Добавить текстовый документ со скриншотами в ветку mybranch, закоммитить и запушить

```
git add sort.c
git commit -m "Add comment 2"
```

### 17. Убедиться, что в github.com две ветки master и mybranch. Запушить master

```
git switch main
git push
```

---

# Оценка 4

## git diff, staged и restore

### 1. Переключитесь на ветку mybranch

Команда: `git switch mybranch`

### 2. Перезапишите содержимое в sort.c, добавив функцию main()

Добавим `main()` с массивом `int a[] = {4, 2, 0, 7};` и вызовом функции сортировки.

### 3. Что вам говорит git diff?

![o4 3](img/4_3.png)

Показывает добавленный `main()`: изменение есть в рабочей папке, но в индекс не добавлено.

### 4. Что вам говорит git diff --staged? Пустой?

![o4 4](img/4_4.png)

Пустой, потому что в индексе ничего нет.

### 5. Добавьте в staged файл sort.c

![o4 5](img/4_5.png)

### 6. Что вам говорит git diff?

![o4 6](img/4_6.png)

Пусто, потому что рабочая папка совпадает с индексом.

### 7. Что вам говорит git diff --staged?

![o4 7](img/4_7.png)

Показывает все добавленные строки (разницу между индексом и последним коммитом).

### 8. Удалите любое из чисел в массиве в sort.c

Удаляем число `2` из массива и сохраняем файл.

### 9. Что вам говорит git diff?

![o4 9](img/4_9.png)

Показывает только удалённое число.

### 10. Что вам говорит git diff --staged?

![o4 10](img/4_10.png)

По-прежнему показывает `main()` с полным массивом.

### 11. Объясните, что происходит

`git diff` сравнивает рабочую папку с индексом. `git diff --staged` сравнивает индекс с последним коммитом. Мы проиндексировали одну версию файла, а потом изменили его ещё раз, поэтому у файла две "версии" с разными изменениями.

### 12. Запустите git status и обратите внимание, что sort.c присутствует дважды

![o4 12](img/4_12.png)

`sort.c` встречается дважды: в **Changes to be committed** и **Changes not staged for commit**.

### 13. Запустите git restore --staged sort.c, чтобы отменить индексацию изменения

Команда: `git restore --staged sort.c`

### 14. Что вам теперь говорит git status?

Файл убран из индекса, но правки в рабочей папке сохранились. Теперь `sort.c` только в  **Changes not staged for commit**.

### 15. Индексируйте изменение (add) и сделайте коммит

```
git add sort.c
git commit -m "Add main to sort.c"
```

### 16. Как выглядит журнал?

Команда: `git log --oneline --graph`

![o4 16](img/4_16.png)

Новый коммит `Add main to sort.c` находится сверху.

### 17. Добавьте в sort.c в main() printf("hello git\n");

Добавим строку `printf("hello git\n");` в `main()` и сохраним файл.

### 18. Каково содержимое sort.c?

![o4 18](img/4_18.png)

`cat sort.c` показывает файл со строкой `printf`.

### 19. Что нам говорит git status?

![o4 19](img/4_19.png)

Показывает статус `modified, not staged`

### 20. Запустите git restore sort.c

![o4 20](img/4_20.png)

### 21. Каково содержимое sort.c?

![o4 21](img/4_21.png)

`restore` безвозвратно откатывает файл до версии из индекса(до последнего коммита).

### 22. Что нам говорит git status?

![o4 22](img/4_22.png)

`nothing to commit, working tree clean`.

### 23. Запушить на удалённый репо ветку

Команда: `git push`

---

## Ветки и ff-merge

Все действия этого раздела выполнены на ветке `main`.

### 1. Создать файл greeting.txt, проиндексировать и закоммитить с сообщением "Add file greeting.txt"

```
git add greeting.txt
git commit -m "Add file greeting.txt"
```

### 2. Добавить в этот файл слово hello, проиндексировать и закоммитить с текстом "Add content to greeting.txt"

```
git add greeting.txt
git commit -m "Add content to greeting.txt"
```

### 3. Создайте ветку с именем feature/uppercase

Команда: `git branch feature/uppercase`

### 4. Переключитесь на эту ветку

Команда: `git switch feature/uppercase`

### 5. Каков вывод git status?

![ff 5](img/4.1_5.png)

`On branch feature/uppercase`, `nothing to commit`.

### 6. Отредактируйте greeting.txt, чтобы он содержал приветствие в верхнем регистре (HELLO)

Заменим `hello` на `HELLO` и сохраним файл.

### 7. Добавьте файл greeting.txt и закоммитьте

```
git add greeting.txt
git commit -m "Uppercase greeting"
```

### 8. Каков вывод git branch?

![ff 8](img/4.1_8.png)

### 9. Каков вывод git log --oneline --graph --all

![ff 9](img/4.1_9.png)

`feature/uppercase` на один коммит впереди `main` линия графа прямая.

### 10. Переключитесь на главную ветку

Команда: `git switch main`

### 11. Используйте cat, чтобы увидеть содержимое файла greeting.txt

![ff 11](img/4.1_11.png)

В `main` всё ещё `hello`

### 12. Сравните ветки

![ff 12](img/4.1_12.png)

Видна замена `hello` на `HELLO`.

### 13. Объедините ветки

![ff 13](img/4.1_13.png)

Поскольку `main` не менялось, будет `Fast-forward`: Git просто переносит указатель `main` вперёд, без нового коммита слияния.

### 14. Используйте cat, чтобы увидеть содержимое файла greeting.txt

![ff 14](img/4.1_14.png)

Теперь в файле `HELLO`.

### 15. Удалите ветку с заглавными буквами (feature/uppercase)

Команда: `git branch -d feature/uppercase`

### 16. Смержить ветку mybranch в master (git merge)

Команда: `git merge mybranch -m "Merge mybranch"`


![ff 16](img/4.1_16.png)

Здесь ветки разошлись, потому что в каждой были свои коммиты. Git создал отдельный коммит слияния, а не fast-forward. Конфликтов не было, так как ветки меняли разные файлы.

### 17. Что выводит git log --oneline --graph --all?

![ff 17](img/4.1_17.png)

Виден коммит слияния `Merge mybranch` с двумя родителями.

### 18. Запушить изменения ветки master на удалённый репо

Команда: `git push`

### 19. Запушить документ с результатами вашей работы

Этот `README.md` запушен в `main`.

---

# Оценка 5

## Конфликт слияния в file.txt

### 1. Создать ветку branch1, переключиться на неё

![c1 1](img/5_1.png)

### 2. Выполнить команду echo "This is a relevant fact" > file.txt

![c1 2](img/5_2.png)

### 3. Закоммитить это изменение

```
git add file.txt
git commit -m "Add relevant fact"
```

### 4. Переключиться на главную ветку и выполнить echo "This is an indispensable truth!" > file.txt

![c1 4](img/5_4.png)

### 5. Закоммитить изменения в master

```
git add file.txt
git commit -m "Add indispensable truth"
```

### 6. Каков вывод git log --oneline --graph --all


![c1 6](img/5_6.png)

Граф показывает расхождение: два коммита на разных ветках от общего предка.

### 7. Использовать git merge, чтобы смержить ветку branch1 в master

![c1 7](img/5_7.png)

Git сообщил `CONFLICT (add/add)` и `Automatic merge failed`: в ветках создан один и файл, но с разным содержимым. Git не знает, какую версию оставить.

### 8. Что показывает git status?

![c1 8](img/5_8.png)

`You have unmerged paths`, файл указан как `both added: file.txt`.

### 9. Посмотреть содержимое file.txt и исправить конфликт

![c1 9](img/5_9.png)

![c1 9](img/5_9(2).png)

Маркер `<<<<<<< HEAD` отмечает версию из `main`, `>>>>>>> branch1` отмечает версию из `branch1`, между ними `=======`. В VS Code выбираем вариант «Принять оба изменения» и сохраняем файл.

![c1 9](img/5_9(3).png)

Маркеров в файле не осталось.

```
git add file.txt
git commit -m "Resolve conflict in file.txt"
```

### 10. Что показывает git log --oneline --graph?

![c1 10](img/5_10.png)

Появился коммит слияния `Resolve conflict in file.txt` с двумя родителями.

### 11. Запушить изменения

Команда: `git push`

---

## Конфликт слияния в mergesort.py

### 1. Находясь в ветке master создать файл mergesort.py с содержимым из base.py

Создадим `mergesort.py` с кодом из `base.py`.

### 2. Проиндексировать файл и закоммитить

```
git add mergesort.py
git commit -m "Add mergesort base"
```

### 3. Создать новую ветку Mergesort-Impl и переключиться на неё

Команда: `git switch -c Mergesort-Impl`

### 4. Содержимое файла mergesort.py заменить на код из righty.py

Заменим всё содержимое файла кодом из `righty.py`.

### 5. Коммитим изменения

```
git add mergesort.py
git commit -m "Mergesort righty"
```

### 6. Переключаемся на master и меняем все содержимое mergesort.py на lefty.py

```
git switch main
```

Заменим всё содержимое файла кодом из `lefty.py`.

### 7. Коммитим изменения

```
git add mergesort.py
git commit -m "Mergesort lefty"
```

### 8. Что показывает git log --oneline --graph?


![c2 8](img/5.1_8.png)

В графе видна развилка: общий коммит с `base` и два разных коммита на `main` и `Mergesort-Impl`.

### 9. Что показывает git branch?

![c2 9](img/5.1_9.png)

### 10. Смержить Mergesort-Impl в master

![c2 10](img/5.1_10.png)

`CONFLICT (content): Merge conflict in lab9_git/mergesort.py`. Версии отличаются порядком строк в `merge_sort2` и именем переменной в `merge_sort4`.

### 11. После исправления всех merge конфликтов запушить в master изменения

Во всех блоках конфликта выбираем одну и ту же версию, чтобы имена переменных не перемешались.

![c2 11](img/5.1_11.png)

Проверим, что файл запускается без ошибок:

![c2 11](img/5.1_11(2).png)

```
git add mergesort.py
git commit -m "Resolve mergesort conflict"
git push
```

### 12. Запушить документ с результатами вашей работы

Итоговый `README.md` запушен в `main`. На GitHub опубликованы ветки `main`, `mybranch`, `branch1`, `Mergesort-Impl`.