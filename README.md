# 🧠 OOP-C- — FULL OOP C++. LETS LEARN!

![C++](https://img.shields.io/badge/language-C%2B%2B-00599C?logo=cplusplus&logoColor=white)
![OOP](https://img.shields.io/badge/%F0%9F%A7%A0-ООП%20от%20struct%20до%20полиморфизма-purple)
![Lessons](https://img.shields.io/badge/потоки-half%201--20%20%2B%20OOP%201--14-blue)
![IDE](https://img.shields.io/badge/IDE-Visual%20Studio-5C2D91?logo=visualstudio&logoColor=white)

> Два параллельных потока одного курса ООП на C++:
> **「half」** (1–20) — мост из процедурного программирования в ООП: классы, конструкторы, свой `Array`, стек, очередь.
> **「OOP」** (1–14) — ядро ООП: наследование, полиморфизм, виртуальные функции, интерфейсы, файловые потоки, итоговая телефонная книга.
>
> Девиз конспектов: каждая итерация урока закомментирована и оставлена в файле — можно читать код как учебник.

Каждая строка таблицы — **кликабельная ссылка** на файл в репозитории.

---

## 🌗 Поток «half» (1–20): от процедурки к ООП

| Урок | Тема | Что оно несёт |
|---|---|---|
| [Console 1 half.cpp](Console%201%20half.cpp) | **struct → class** | Формула перехода «функции переезжают из глобалки в структуру»; `Cat` и дальше — `Car/Book/Smartphone/Pen/Headphones`: поля + методы `Drive/Call/Write/PlayMusic`, `public:` |
| [Console 2 half/](Console%202%20half/) | **Инкапсуляция** | Проблема валидации структур (`age = -5` → баг); `private` поля, **сеттеры с проверкой диапазона** (`SetAge` 0–150), геттеры; взаимодействие объектов `Cat.Play(Person)` — «программа состоит из объектов, обменивающихся сообщениями» |
| [Console 3 half.cpp](Console%203%20half.cpp) | **Повторение урока 1** | Те же 5 предметных классов — закрепление синтаксиса до конструкторов |
| [Console 4 half.cpp](Console%204%20half.cpp) | **Конструкторы + полный Set/Get** | `Car() : wheels(4), fuel_level(100) {}` — конструктор по умолчанию со списком инициализации; private-поля, валидирующие сеттеры и геттеры для всех полей, `max(0, ...)` в методах поведения |
| [Console 5 half.cpp](Console%205%20half.cpp) | **this-> в сеттерах** | Компактные `SetBrand(string brand) { this->brand = brand; }` — те же классы, но без дублирования имён; чистая каркасная версия |
| [Console half 6/](Console%20half%206/) | **Конструкторы подробно** | Перегрузка конструкторов, **конструктор без параметров ≠ «по умолчанию»**, вызов сеттеров из конструктора, конструктор с датой рождения через `GetSystemTime`, **делегирование** `Person() : Person("Mykola", 18, ...)`, поля-указатели и выделение памяти в `setName`, `sizeof(Person)` |
| [Console half 7/](Console%20half%207/) | **Свой класс Array** | Рождение «своего vector»: `AddToBack/RemoveFromBack/AddToFront/RemoveFromFront`, `SortAZ` через `std::sort`, `Shuffle`, конструкторы пустой/из массива, **деструктор** `~Array()` и очистка памяти |
| [Console half 8/](Console%20half%208/) | **КК + static + операторы** | **Конструктор копирования**: поверхностное копирование = двойной `delete` = вылет; `Enemy::enemy_count` — статическое поле-счётчик с лимитом 10 объектов и `throw`; **перегрузка операторов**: `operator+=`, `operator<<`, `operator>>` как глобальные функции; `Array` с capacity ×2 |
| [Console half 9.cpp](Console%20half%209.cpp) | **Array: глубокий КК + static** | Итерации конструктора копирования с глубоким копированием, static-счётчик добавлений, тесты на утечку `for(;;) a.AddToBack(rand())` |
| [Console half 10.cpp](Console%20half%2010.cpp) | **Операторы как глобальные функции** | `operator+= / -= / << / >>`; правило «нельзя перегрузить для существующих операндов»; `ostream& cout` как имя параметра — затенение стандартных потоков 😄 |
| [Console half 11.cpp](Console%20half%2011.cpp) | **Array: полный API** | `Insert/RemoveByIndex/RemoveByValue/IndexOf/LastIndexOf/Reverse/Shuffle`, конструктор копирования и деструктор — почти полный набор STL-поведения своими руками |
| [Console half 12/](Console%20half%2012/) | **Стек на статическом массиве** | `Stack` с `static const SIZE=10`: `Push/Pop/Peek/IsEmpty/IsFull`, `throw "Stack overflow!"` — первое знакомство с исключениями |
| [Console half 13.cpp](Console%20half%2013.cpp) | **Функции + WinAPI-консоль** | `SetColor/Line/Rectangle` через `SetConsoleTextAttribute/SetConsoleCursorPosition`, `Cube`, `IsCheck` (простота числа) — чистая практика процедурки перед ООП |
| [Console half 14.cpp](Console%20half%2014.cpp) | **Функции с массивами** | `Average/FindMinMax/ReverseArray` — ДЗ на функции, без классов |
| [Console half 15.cpp](Console%20half%2015.cpp) | **Раннее ООП: 5 предметных классов** | Инкапсуляция + валидация + **делегирующий конструктор** `Car() : Car(...)`. Известный артефакт: в конце файла — одинокий `x` после `}`, файл не компилируется |
| [Console half 16.cpp](Console%20half%2016.cpp) | **Array с capacity-механикой** | `Insert/RemoveByIndex/RemoveByValue/Sort/Reverse/Shuffle` поверх capacity ×2, свой Shuffle через rand (не Fisher–Yates) |
| [Console half 17.cpp](Console%20half%2017.cpp) | **Очередь с приоритетом** | `struct Element{value,priority}` + композиция `PriorityQueue` владеет `Array`, вставка по приоритету, `throw "Queue is empty!"` |
| [Console half 18.cpp](Console%20half%2018.cpp) | **Композиция + static-счётчик** | `Student` объединяет `Date`, `Address` и три `Array` оценок; `static counter` с `GetCount()`, КК и деструктор корректируют счётчик |
| [Console half 19/](Console%20half%2019/) | **Чистый шаблон VS** | Hello World болванка — урок под номером 19 так и не дописан 😅 |
| [Console half 20.cpp](Console%20half%2020.cpp) | **Правило трёх** | Большое ДЗ: `operator[]` (с dummy при выходе за границы), `==/!=`, `operator=` с проверкой самоприсваивания, `<<`/`>>` как friend, конструктор преобразования из `string` и `operator string()` |

## 🧠 Поток «OOP» (1–14): ядро ООП

| Урок | Тема | Что оно несёт |
|---|---|---|
| [Console С++ OOP1/](Console%20%D0%A1%2B%2B%20OOP1/) | **Односвязный список руками** | `Node` с конструктором и `next`, `new` в куче — «стек маленький, 1 МБ»; эволюция от одного узла к списку с head/tail |
| [Console C++ OOP2.cpp](Console%20C%2B%2B%20OOP2.cpp) | **Список: построение head→next** | Связывание узлов 3→2→1 через `head = current`, обход `head->next->next->value` |
| [Console C++ OOP3/](Console%20C%2B%2B%20OOP3/) | **Агрегирование vs композиция** | Пираты: `Pirate` владеет `PegLeg/HandHook/EyePatch` — порядок вызова конструкторов/деструкторов; Yo-ho-ho 🏴‍☠️ и `canMakeSelfy` |
| [Console C++ OOP4/](Console%20C%2B%2B%20OOP4/) | **Класс-контейнер SinglyLinkedList** | `private head/tail/count` + методы добавления/вставки/удаления/поиска; удаляемый узел назван `sacrifice` — узел-жертва 🙏 |
| [Console C++ OOP5/](Console%20C%2B%2B%20OOP5/) | **Вложенные классы, friend, наследование** | `Pirate` с вложенными `PegLeg/HandHook/EyePatch`, `friend class` и `friend int main()`, наследование `Person→Student→Aspirant` с явным вызовом конструктора базы `: Person(...)` и override `Print` |
| [Console C++ OOP6DZ.cpp](Console%20C%2B%2B%20OOP6DZ.cpp) | **ДЗ: цепочка наследования** | `Person→Student→Aspirant`, вызов `Person::Print()` из переопределённой версии; честный баг: «C-TOR WITH 3 PARAMS» при 4 параметрах |
| [Console C++ OOP7/](Console%20C%2B%2B%20OOP7/) | **Полиморфизм и virtual** | Раннее vs позднее связывание, `virtual`, массив `Transport*` со случайными наследниками `Car/Bike/Tram`, разбор VMT/vfptr в комментариях; опасный каст `((Car*)ptr)->Bibik()` как UB-пример |
| [Console C++ OOP8DZDESKR.cpp](Console%20C%2B%2B%20OOP8DZDESKR.cpp) | **ДЗ: экосистема континентов** | `Continent`, `Herbivore→Wildebeest/Bison`, `Carnivore→Lion/Wolf` — хищники охотятся через указатели на базовый класс; тонкость: `Info()` потомков без параметра не является override |
| [Console C++ OOP9/](Console%20C%2B%2B%20OOP9/) | **virtual/override/final + абстрактные классы** | `virtual`/`override`/`final`, **виртуальный деструктор** (без него — утечка 100 000 Б, `while(true) new Truck` наглядно), `=0`-методы, VTABLE, `bubble_sort<T>` как статический полиморфизм; фирменное «ХАЛЕПА!!!» |
| [Console C++ OOP10/](Console%20C%2B%2B%20OOP10/) | **Интерфейсы** | `__interface` (MSVC), «интерфейс = класс − реализация», множественная реализация `Pigeon : Bird, IFlyable, IEdible`, полиморфная `OpenTheDoorBy(IOpenable&)` — дверь можно открыть даже классом `Leg` 🦵 |
| [Console C++ OOP11/](Console%20C%2B%2B%20OOP11/) | **Файловые потоки: конспект** | `ifstream/ofstream`, текстовый vs бинарный режим, `get/put/getline`, `seekg/seekp/tellg`, Unicode через `codecvt_utf8`, обход каталогов, `mkdir/remove/rename`; ключевой вопрос: почему объект с полями-указателями нельзя «в лоб» записать в файл |
| [Console C++ OOP12/](Console%20C%2B%2B%20OOP12/) | **Файловые потоки: рабочая версия** | Бинарная запись массива и `struct Student`, seek, размер файла, рекурсивный `DirectorySize`; финал `Sleep(INFINITE)` — вечное зависание как демонстрация |
| [Console C++ OOP13.cpp](Console%20C%2B%2B%20OOP13.cpp) | **Итоговая ДЗ: телефонная книга ООП** | Абстрактный `Record`, полиморфные `print()/saveToFile()`, **свой шаблонный контейнер `MyArray<T>`**, класс `ContactBook` с сохранением/загрузкой файла и меню — дипломный проект курса |
| [Console C++ OOP14.cpp](Console%20C%2B%2B%20OOP14.cpp) | **Множественное наследование + интерфейсы** | Супергерои Marvel: `Human/Animal/God` + `Good/Bad`, массив агрегированных `Ability*` (Flight, XRayVision, Bulletproof…); «магия» определения полёта — сравнением `getName() == "Політ"` 🤦 |

## 🧪 Практика и вспомогательное

| Файл | Тема | Что оно несёт |
|---|---|---|
| [Console С++ Praktika.cpp](Console%20%D0%A1%2B%2B%20Praktika.cpp) | **Практика наследования** | `Person→Student/Firefighter`, protected-поля, вызов родителя из переопределённого метода |
| [Console С++ OOPPraktika/](Console%20%D0%A1%2B%2B%20OOPPraktika/) | **Практика интерфейсов** | `__interface ButyStudentom` (быть студентом) с `Study/Sleep/Party` и класс `Nikita`: «Никита тусить з друзями всю ніч!» |
| [Console C++ OOPexample.cpp](Console%20C%2B%2B%20OOPexample.cpp) | **Пример раннего связывания** | `Base*` на `Delivered` (да, Derived опечатано) без `virtual` — выведется «Base class»: мини-демо зачем нужен `virtual` |
| [Console C++OOPTIKTOK/](Console%20C%2B%2B%20OOPTIKTOK/) | **Двусвязный список** | `Node` с `prev/next`, вставка в конец, обход; честно: хвост `four` мутирует, память не освобождается — учебная утечка |
| [MazeDZ.cpp](MazeDZ.cpp) | **Лабиринт (процедурный)** | HP/энергия/монеты/аптечки/кофе, `MessageBoxA` WIN/FAIL — та же игра, что в [Cplusplus](https://github.com/ZemNyux/Cplusplus), здесь как исходник ДЗ |
| [Myarray.cpp](Myarray.cpp) + [myarray.h](myarray.h) | **Модульный массив (до ООП)** | Функции `pushFront/popBack/insertAt/...` в заголовке + демо в main — отправная точка, которую потом переписали классом `Array` |

---

## 📝 Заметки из практики

- **Два потока — один курс**: `half` шёл параллельно с `OOP` (по «полупар»), поэтому темы пересекаются: Array в half 7–11 и 16, конструкторы в half 6 и 15 — это одна и та же тема с разных заходов.
- **КК — главная ловушка курса**: half 8 показывает, что поверхностный `Array copy = original` даёт два указателя на одну память и двойной `delete` → вылет. Решение — глубокое копирование, которое потом живёт в half 9/11/16.
- **static без магии**: `Enemy::enemy_count` объявлен **за пределами класса** (`unsigned int Enemy::enemy_count = 0;`) — курс честно называет его «глобальной переменной с namespace».
- **Лимит объектов через throw**: в half 8 конструктор кидает исключение на 11-м объекте — первое знакомство с исключениями ещё до стека (half 12).
- **Артефакты, которые не компилируются** (оставлены как есть, история курса): лишний `x` в конце [Console half 15.cpp](Console%20half%2015.cpp), `;` после main в [OOP6DZ](Console%20C%2B%2B%20OOP6DZ.cpp), моджибейк-комментарии в [myarray.h](myarray.h).
- **OOP13 — венец курса**: телефонная книга, где `MyArray<T>` — это класс `Array` из half-потока, доведённый до шаблона. Отсюда прямая дорога в C# и generic-коллекции.

## 🗺️ Куда всё выросло

```
[Cplusplus] структура → указатели → dyn-массивы → файлы
        │
        ▼
Поток half: class + encapsulation + конструкторы + свой Array + Stack/Queue + правило трёх
        │
        ▼
Поток OOP: наследование → virtual/полиморфизм → абстрактные классы → интерфейсы
        │       → файловые потоки → [OOP13] MyArray<T> + ContactBook
        ▼
[Csharp](https://github.com/ZemNyux/Csharp) — та же лестница на C#: классы → ООП → generics → ASP.NET Core
```

## 🔗 Соседние репозитории

| Репозиторий | Связь |
|---|---|
| [Cplusplus](https://github.com/ZemNyux/Cplusplus) | Фундамент: 23 урока от cout до файлов. Здесь `MazeDZ` и `Myarray` — процедурные версии, там их истоки |
| [Console-Project](https://github.com/ZemNyux/Console-Project) | Телефонная книга (процедурная, на `Contact**`) — до-ООП-версия итогового проекта OOP13 |
| [Csharp](https://github.com/ZemNyux/Csharp) | Тот же курс на C#: наследование, интерфейсы, generics вместо шаблонов |
| [DB](https://github.com/ZemNyux/DB) | Win32/многопоточность/EF Core — куда ушёл путь после ООП |
