## Structure

* [Course timetable](#course-timetable)
* [Course links](#course-links)
* [Useful materials for android developer](#useful-materials-for-android-developer)

## Course timetable
* *#0 Intro. Yonatan Levin* <br>
05.09.2018 - Avito
* *#1 Hello world. Sergey Ryabov* <br>
11.09.2018 - Avito
* *#2 Views. Alexander Blinov* <br>
19.09.2018 - Avito
* *#3 Lists and adapters. Sergey Ryabov* <br>
26.09.2018 - Avito
* *#4 Threads. Alyona Manyukhina* <br>
10.10.2018 - Avito
* *#5 Networking. Alexey Bykov* <br>
16.10.2018 - Avito
* *#6 Persistency. Alexander Blinov* <br>
30.10.2018 - SuperJob
* *#7 Fragments. Eugene Matsyuk* <br>
06.11.2018 - SuperJob
* **#8 Background and Services. Eugene Matsyuk** <br>
13.11.2018 - SuperJob
* **#9 Architecture. Alexey Bykov** <br>
27.11.2018 - SuperJob
* **#10 Missing parts. Alexander Blinov** <br>
04.12.2018 - SuperJob
* **#11 Preparing to the hackathon (lecture). Alyona Manyukhina** <br>
12.12.2018 - SuperJob
* **#12 Hackathon!** <br>
15.12.2018 - Avito

## Course links
* [Lectures & Homework](https://drive.google.com/open?id=104nGaRQJD8K_Lrh_HwZOi_EMEwydA8mK)
* [Videos](https://www.youtube.com/watch?v=WySd3L0G4PQ&list=PLjLCGE4bVpHChlptwNJW3is1lvO5wxFBu)
* [NYTimes Homework App](https://github.com/Android-Academy-MSK/NYTimes)
* [Code](https://github.com/Android-Academy-MSK)
* [Join Slack](https://join.slack.com/t/android-academy-msk/shared_invite/enQtNDQ5NTUzMjYzMjE3LWM3YzE0MDYxNzFhMThkNmIzZTU5MGNlZTU2N2UxYjAxMzczYjE1MzAyMDcyYjdiYjZiNDBiM2RhMjliNThlYjI)

## Useful materials for android developer

### Android

1. **Android. Программирование для профессионалов. Харди, Филлипс, Стюарт, Марсикано** <br>
Отличная книга для начинающих, лучше не попадалась. Разве что *Head First* по Android-у, но там все разжевано совсем до уровня каши.
2. **Проектирование пользовательского интерфейса в Android. Ян Клифтон** <br>
Все о том, как научиться верстать профессиональные интерфейсы и реализовывать в коде все то, что напридумывали ваши дизайнеры. Не хватает разве что информации о Material Design 2.0 - он вышел позже
3. **Эффективное использование потоков в операционной системе Android. Андерс Ёранссон** <br>
Лучшая книга именно по андроидовской многопоточности (как раз тема сегодняшней лекции). С обзором понятия тредов, оргранизации concurrency в Java, линуксовых потоков, андроидовских классов для многопоточности и как все это связано вместе. Не хватает только обзора RxJava, но это исправляет следующая книга.
4. **The Busy Coder's Guide to Android Development** <br>
Библия андроида. Постоянно обновляемый источник информации по теме. 
5. **Android Internals: A Confectioner's Cookbook. Джонатан Левин** <br>
Хардкорный взгляд на платформу изнутри, море полезной информации. В конце года должен выйти второй том - с погружением в кишки с точки зрения как раз программистов, уже обновленный под реалии Android Pie.

### Java

1. **Thinking in Java. Bruce Eckel** <br>
Классика на все времена.
2. **Effective Java 2. Joshua Bloch** <br>
Хорошо вправляет мозги, особенно начинающим. Когда я первый раз прочитал данную книгу, я не понимал, как я раньше то жил :smiley: Хорошие советы, как писать хороший код на Java.
3. **Java Concurrency in Practice. Брайан Гоец** <br>
Каждый, кто хочет разбираться с многопоточкой, должен ее прочитать.

### RxJava

1. **Реактивное программирование с применением RxJava. Нуркевич, Кристенсен** <br>
Must-have для тех, кто хочет разобраться, зачем оно, как работает и когда что применять. Увы, про RxJava 2 информации минимум (она вышла позже), но основы не слишком сильно изменились, книга актуальна до сих пор.

### Kotlin

1. **Kotlin в действии. Дмитрий Жемеров, Светлана Исакова** <br>
И так все понятно, в общем-то. Кстати, уже всплывал вопрос "Стоит ли учить Java, если я начинаю сразу с Котлина?". Так вот - да, безусловно. Почти все исходники андроида написаны на ней, и разобраться, что происходит, в случае проблем вам будет очень тяжело. Ну и JVM у языков одна и та же и развивалась она как раз под нужды джавы - многие синтаксические (и прочие) решения разработчиков котлина связаны именно с необходимостью поддержки совместимости с ней. Не будете знакомы с Java - просто их не заметите и не поймете.

### How to write clean code

1. **Чистый код. Роберт Мартин** <br>
Отличная книга, рассказывающая, как не гавнокодить.
2. **Совершенный код. Макконнелл** <br>
Тоже отлично прочищает мозги.
3. **The Clean coder. Робер Мартин** <br>
Хорошие советы разработчикам.
4. **Refactoring. Мартин Фаулер** <br>
Как писать плохой код, и как - хороший
5. **Working effectively with Legacy code. Michael Feathers** <br>
Про боль, которая знакома каждому. Как бороться с легаси.

### How to write tests

1. **Экстремальное программирование. Кент Бек** <br>
Как писать с TDD. Учит мыслить тестами.
Сразу вкину со своей стороны. Писать в парадигме "сначала тесты, потом код" - ну такое себе, много оверхеда. Писать тесты после того, как весь код написан - вы по сути лишаете себя преимущест написания тестов во время написания кода. А вот двигаться итерациями типа "реализовал конкретный бизнес-сценарий - покрывай тестами - далее другой бизнес-сценарий - снова тесты - и так по кругу" - это работает.
Слышал много жалоб из разряда - вот я сейчас реализовываю фичу, пишу тесты, но много неясного и придется все переделывать. Так вот перед началом реализации фичи выпишите себе все неясные моменты, все, что нуждается в проверках. Проэкспериментируйте (код будет грязным, но ничего страшного), убедитесь, что ваш подход работает и неясных мест не осталось. А дальше начинайте писать как нужно, двигаясь итерациями и добавляя тесты.
Конечно, все равно есть вероятность, что что-то придется переделывать. Но! У вас есть тесты, а значит, вы ничего не упустите.

### Architecture

1. **Паттерны проектирования. Банда четырех** <br>
Основа основ по паттернам. Это некая постоянная справка, которая должна быть под рукой.

### Useful articles

[Антон Дудаков — Рождение, жизнь и смерть, или Что происходит с приложением в системе](https://www.youtube.com/watch?v=EId85wGrVNw) <br>
[Android Application Launch explained: from Zygote to your Activity.onCreate()](https://android.jlelse.eu/android-application-launch-explained-from-zygote-to-your-activity-oncreate-8a8f036864b) <br>
[Making Retrofit Work For You by Jake Wharton](https://www.youtube.com/watch?v=t34AQlblSeE) <br>
[Advocating Against Android Fragments](https://medium.com/square-corner-blog/advocating-against-android-fragments-81fd0b462c97) <br>
[Demystifying Android’s commitAllowingStateLoss()](https://medium.com/inloopx/demystifying-androids-commitallowingstateloss-cb9011a544cc) <br>





