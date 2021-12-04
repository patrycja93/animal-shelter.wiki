# Learning

Document hold Java's topics which are planned to be learned.

## Schedule

| Topic | Description | Start date | Finished |
|-------|-------------|------------|----------|
|Collections| Basic collections, Interfaces & the most popular implementations, key features of List, Set as well as Map.| 19.08.2021 | yes |
|Exception| How to throw exception in Java, good practices, how handle exception, runtime vs compile time exceptions, custom exceptions, exceptions vs errors.  | 14.09.2021 | yes |
|Streams| Java streams and lambdas (mostly streams)|01.10.2021| yes |
|Java features from 8 to 17 | What was introduced in which Java version. Main focus on version between 8 to 17. | 23.11.2021 | no |

## Interview questions & answers

|Topic|Question|Answer|
|-----|--------|------|
|Collections Framework|||
|Exceptions|Jak zgłaszamy wyjątki?|W nagłówku metody umieszczamy "throws" i piszemy nazwę klasy|
|Exceptions|Jak zasygnalizować, że metoda może zwrócić więcej niż jeden TYP wyjątku?| Po słówku "throws" napisać typy klas po przecinku|
|Exceptions|Jakie wyjątki można łapać?|Te, które w hierarchii dziedziczenia, nie mają klasy RuntimeException.|
|Exceptions|Jak należy prawidłowo przesłonić metodę, któa zgłasza wyjątek?| 1. Wyjątek w podklasie, nie może być bardziej ogólny niż w metodzie nadklasy. 2. Jeżeli metoda w nadklasie nie zgłasza wyjątku, metoda w podklasie też nie może zgłosić wyjątku.|
|Exceptions|Jak przechwycić wyjątek?| W bloku try-catch.|

## Topic proposition

Vote on topic from 1 to 5.

|Topic|Patrycja|Andrzej|Taken|
|-----|--------|-------|-----|
|Advanced Collections||2||
|Exception in Java||4|yes|
|JVM & Garbage collector||2||
|java.lang package||3||
|java.util package apart from collections||4||

## Resources for learning:
* https://dev.to - nice portal with many interesting article
* https://spring.io/guides/tutorials/rest/ - how to build REST services