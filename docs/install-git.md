Установка Git состоит из четырёх шагов: определить ОС, поставить Git её штатным способом, проверить версию и задать имя и email.

Алгоритм
Определите ОС: Windows, macOS или Linux.

Проверьте, не установлен ли Git: выполните git --version. Если версия выводится, установка не нужна.

Установите Git по инструкции для своей ОС (ниже).

Проверьте установку командой git --version.

Выполните начальную настройку (последний раздел).

Установка по ОС
Windows

Скачайте установщик с официального сайта: git-scm.com/download/win. 64-битная версия загружается автоматически.

Запустите файл от имени администратора и примите лицензию.

Оставьте путь по умолчанию C:\Program Files\Git.

Выберите компоненты. Стандартный набор — Git Bash и Git GUI.

Выберите редактор для сообщений коммитов и имя начальной ветки.

В настройке PATH выберите «Git from the command line and also from 3rd-party software».

В выборе SSH-клиента оставьте Use bundled OpenSSH.

Для библиотеки TLS рекомендуют native Windows Secure Channel.

Для окончаний строк подойдёт «Checkout Windows-style, commit Unix-style».

В качестве эмулятора терминала оставьте MinTTY.

В дополнительных опциях оставьте значения по умолчанию, включая Git Credential Manager.

Нажмите Install, затем Finish.

macOS

Установите Homebrew и выполните brew install git.

Linux

Debian/Ubuntu: sudo apt install git. Более свежую версию можно получить через PPA:

text
sudo apt-add-repository ppa:git-core/ppa
sudo apt-get update
sudo apt-get install git
Fedora/RHEL/CentOS: sudo dnf install git-all.

Из исходников (Linux)

Сначала установите зависимости, затем скачайте архив с релизом и выполните:

text
tar -zxf git-2.8.0.tar.gz
cd git-2.8.0
make configure
./configure --prefix=/usr
make all doc info
sudo make install install-doc install-html install-info
В этом примере версия указана как в документации. Подставьте номер актуальной версии.

Проверка и настройка
text
git --version
git config --global user.name "Ваше Имя"
git config --global user.email "you@example.com"
Команда git --version должна вывести номер версии. Имя и email попадут в авторство ваших коммитов.

Как настроить SSH-ключ для GitHub
С чего начать изучение Git
Как настроить имя и email в Git
Какие базовые команды Git нужны новичку
Как создать свой первый репозиторий
