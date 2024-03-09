# Добро пожаловать в XEngine!
Данная Wiki поможет вам преодолеть все трудности, которые могут возникнуть при разработке на программном слое XEngine.  
Если вам нужен именно редактор среды (конфигурация с подготовленным интерфейсом и сборкой), то используйте [XEditor](https://github.com/xanytka-devs/xeditor).

# Создание первого проекта
Для начала разработки вам необходим пустой проект. Давайте разберёмся во вариантах его создания:
## Менеджер проектов (в разработке)
На данный момент самый простой вариант создания проектов вне готовых конфигураций.  
Всё, что нужно сделать - запустить **prj_manager.cmd**. В нём вы должны указать название проекта и выбрать, будете ли вы использовать сборку через **CMake**.
## Вручную
Надо хардкора? Если нет, то идите дальше: ([след. пункт](https://github.com/xanytka-devs/xengine/wiki/Базовые-знания/01-Первый-треугольник)).  
Если же не шутить, то это очень просто.
1. Создаём папку для проекта 
Если вы используете **CMake**, то лучше создавайте папку прямо в папке с клонировнным репозиторием XEngine.
2. В папке проекта создаём файл **main.cpp**
3. Если вы используете **CMake**  
Создайте в папке вашего проекта файл **CMakeLists.txt** с содержимым:
``` cmake
cmake_minimum_required(VERSION 3.12)
project(название_проекта)
set(PROJECT_NAME название_проекта)
set(PRJ_ALL
	main.cpp
)

add_executable(${PROJECT_NAME}
	${PRJ_ALL}
)
target_link_libraries(${PROJECT_NAME} xengine glm)
target_compile_features(${PROJECT_NAME} PUBLIC cxx_std_17)
target_include_directories(${PROJECT_NAME} PUBLIC includes)
target_include_directories(${PROJECT_NAME} PRIVATE src)

set_target_properties(${PROJECT_NAME} PROPERTIES RUNTIME_OUTPUT_DIRECTORY ${CMAKE_BINARY_DIR}/bin/)
```
После этого сохраните файл. Теперь перейдите в корневую папку XEngine и в лежащий там **CMakeLists.txt** добавте в конец файла:
``` cmake
add_subdirectory(название_проекта)
```
Сохраните файл и сконфигурируйте обстановку используя **CMake (cmake-gui)** или **AutoCMake.cmd** в той же папке.
4. Если вы не используете **CMake**  
*Пункт незавёршен. Потычте кабана по имени DoggySasha чтобы он дописал.*

# Заключение
На этом данная статья закончена. Как улучшение комфорта использования Wiki в каждой следующей статье в конце документа будет две кнопки (одна на статью назад, другая - вперёд).  
[<- На страницу XEngine](https://github.com/xanytka-devs/xengine) | [Первый треугольник ->](https://github.com/xanytka-devs/xengine/wiki/01-Первый-треугольник)