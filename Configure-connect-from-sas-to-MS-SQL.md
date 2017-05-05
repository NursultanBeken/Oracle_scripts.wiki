# шаг 1 поставить unixODBC
Во первых проверить может уже установлено
чекнуть версию установленного unixODBC
isql --version
Если не установлено скачиваем например unixODBC-2.3.0.tar.gz или более позднею версию
переходим в папку с архивом
tar -xz -f unixODBC-2.3.2.tar.gz
cd unixODBC-2.3.2
export CPPFLAGS="-DSIZEOF_LONG_INT=8"
./configure --prefix=/usr --libdir=/usr/lib64 --sysconfdir=/etc --enable-gui=no --enable-drivers=no --enable-iconv --with-iconv-char-enc=UTF8 --with-iconv-ucode-enc=UTF16LE --enable-stats=no 1> configure_std.log 2> configure_err.log
make 1> make_std.log 2> make_err.log
sudo make install 1> makeinstall_std.log 2> makeinstall_err.log
Команды для проверки что все успешно установлено
ls -l /usr/lib64/libodbc*
odbc_config --version --longodbcversion --cflags --ulen --libs --odbcinstini --odbcini
odbcinst -j
isql --version
# шаг 2 поставить Microsoft ODBC Driver 
Скачиваем архив https://www.microsoft.com/en-us/download/details.aspx?id=36437
переходим в папку с архивом
tar -xz -f msodbcsql-11.0.2270.0.tar.gz
cd msodbcsql-11.0.2270.0
(ВНИМАНИЕ Создайте резервную копию odbcinst.ini. Установка драйвера обновляет odbcinst.ini. Файл odbcinst.ini содержит список драйверов, которые зарегистрированы с помощью диспетчера драйверов unixODBC)
./install.sh verify команда показывает, установлено ли на компьютере необходимое программное обеспечение для поддержки драйвера ODBC в Linux
./install.sh install --accept-license --force 1> install_std.log 2> install_err.log
Проверка что все ок
ls -l /opt/microsoft/msodbcsql/lib64/
тут прописываем путь к драйверу
cat /etc/odbcinst.ini


Проверить shared библиотеки 
ldd /opt/microsoft/msodbcsql/lib64/libmsodbcsql-11.0.so.2270.0

Если libodbcinst.so.1 => not found
то прописать необходимый симлинк




