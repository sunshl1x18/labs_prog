-Оценка 3-
1. Вывод  начального git status:

![git status](img/3_1.png) 

2. Вывод начального git log:

![git status](img/3_2.png)

3. Создаем файл sort.c с функцией сортировки: 

![git status](img/3_3.png)

4. Файл sort.c находится в Untracked files(красный):

![git status](img/3_4.png)

5. Добавляем файл в область stage(add):

![git status](img/3_5.png)

6. Теперь sort.c находится в Сhanges to be committed(зелёный):

![git status](img/3_6.png)

7. Коммитим изменение:

![git status](img/3_7.png)

8. Теперь git status выводит "nothing to commit, working tree clean": 

![git status](img/3_8.png)

9. Добавляем комментарий в файл:

![git status](img/3_9.png)

10. После добавления комментария файл переносится в Changes not staged for commit(красный):

![git status](img/3_10.png)

11. Добавляем изменение файла(add):

![git status](img/3_11.png)

12. После добавления add git status выводит "nothing to commit, working tree clean":

![git status](img/3_12.png)

13. Изменяем файл(удаляем комментарий):

![git status](img/3_13.png)

14. Коммитим второе изменение:

![git status](img/3_14.png)

15. Из-за того, что не делали add, коммит не фиксирует второе изменение, оно остается в Changes not staged. В журнале отражаются все сохранения:

![git status](img/3_151.png)

![git status](img/3_15.png)

16. Коммитим последнее изменение:

![git status](img/3_16.png)

17. Пуш:

![git status](img/3_17.png)

-Ветки-

1. Создаем ветку mybranch:

![git status](img/3.1_1.png)

2. 

![git status](img/3.1_2.png)

3. Переключаемся на ветку mybranch:

![git status](img/3.1_3.png)

4. 

![git status](img/3.1_4.png)

![git status](img/3.1_4(2).png)

5. 

![git status](img/3.1_5.png)

6. 

![git status](img/3.1_6.png)

7. 

![git status](img/3.1_7.png)

8. 

![git status](img/3.1_8.png)

9. 

![git status](img/3.1_9.png)

10. 

![git status](img/3.1_10.png)

11. 

![git status](img/3.1_11.png)

12. 

![git status](img/3.1_12.png)

13. 

![git status](img/3.1_13.png)

14. 

![git status](img/3.1_14.png)

15. 

![git status](img/3.1_15.png)

16. 

![git status](img/3.1_16.png)

17. 

![git status](img/3.1_17.png)