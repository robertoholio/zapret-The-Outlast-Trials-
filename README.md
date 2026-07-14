# 🛠️ Обход блокировок **The Outlast Trials** + Discord и YouTube 

Данная сборка представляет собой модифицированную версию оригинальной утилиты **zapret** (от автора bol-van) и форков для обхода блокировок **The Outlast Trials** + Discord и YouTube.

## 👥 Благодарности и первоисточники (Credits)

1. **Оригинальный проект Zapret** — Автор: [bol-van (ValdikSS)](https://github.com/flowseal/zapret-discord-youtube/releases). Вся основа взята от этого проекта  .
2. **База для обхода Discord/YouTube** — Использовались наработки из популярных конфигураций (на базе скриптов Flowseal / youtubediscord).
3. **Руководство в Steam** — За основу решения сетевой проблемы The Outlast Trials взято [данное руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3595618941). Из него были заимствованы два ключевых домена для разблокировки серверов игры.
---

## 🔧 Что изменено в этой модификации?

* **Изменен поиск портов:** В скриптах с `1alt` по `12alt` изменен поиск UDP и TCP трафика.
* **Добавлены домены:** Чтобы Discord (включая голосовые каналы/войс) и игра *The Outlast Trials* могли работать одновременно, в списки были добавлены следующие хосты:
  * `d1nuk0765tdt4.cloudfront.net`
  * `compute-1.amazonaws.com`
  * `api.epicgames.dev`
  * Серия голосовых серверов Discord: от `c-ams01.discord.gg` до `c-ams10.discord.gg`.

> 💡 **Примечание по серверам Discord только сервера  (Роттердам) будет  работать!!!! :** При игре с друзьями голосовая связь идет в основном через сервера `c-ams01` – `c-ams99`. При желании вы можете убрать лишние строки из конфига и добавить свои , но сборка отлично работает и без этого, не ломая войс.

---

## 🚀 Инструкция по установке и запуску

Чтобы правильно запустить обход и избежать конфликтов со старыми службами, строго следуйте этим шагам:

### Шаг 1. Очистка старых списков (Обязательно)
1. Разархивируйте на рабочий стол и откройте папку с данной программой.
2. Найдите файл `service.exe`  и запустите его от имени Администратора.
   <img width="1765" height="844" alt="1" src="https://github.com/user-attachments/assets/68731224-2497-4ba7-ae4a-af9cefc9c6f6" />
4. В открывшемся консольном меню **нажмите клавишу `2`**, чтобы полностью очистить и удалить старые установленные службы обходы `zapret`.
   <img width="538" height="212" alt="2" src="https://github.com/user-attachments/assets/3d581561-f196-4d49-b6ed-8cfd162da7ec" />
 
### Шаг 2. Запуск нужного режима
1. После очистки откройте один из alt , который соответствует вашему провайдеру/способу обхода он может быть любым из 12 доступных
   <img width="1919" height="1079" alt="1,2" src="https://github.com/user-attachments/assets/f88179ef-58f7-45d9-8aeb-60204c4d655b" />
2. С этого момента обход активен. Сверните окно консоли и можете запускать *The Outlast Trials*
   <img width="1919" height="1077" alt="1,3" src="https://github.com/user-attachments/assets/b603736b-871e-4cbe-96a5-57b303233bac" />
### Шаг 3. Запуск Discord 
1. откройте Discord и зайдите в голосовой чат который вы можете изменять и делайте как представлено на картинках
2. <img width="301" height="685" alt="3" src="https://github.com/user-attachments/assets/1f1b7a6f-87fc-4c20-8ad6-8cff542e2efe" />
3. <img width="1049" height="648" alt="4" src="https://github.com/user-attachments/assets/80471d78-b18c-4074-a058-3751637355d1" />
4. <img width="1919" height="1079" alt="5" src="https://github.com/user-attachments/assets/9bebccc4-3d1a-4c24-9772-835f234f4bb5" />
5. <img width="979" height="306" alt="6" src="https://github.com/user-attachments/assets/bcef2ef6-1bf4-4098-aebd-cd380049f533" />
6. <img width="1919" height="1079" alt="7 " src="https://github.com/user-attachments/assets/97d87001-2b62-433a-aa6d-336ea4788637" />
7. <img width="1229" height="848" alt="8" src="https://github.com/user-attachments/assets/24859f33-990f-4330-9abb-9d138a675003" />
8. Все готово, приятной вам игры!!!
---
*Дисклеймер: Сборка предоставляется "как есть" в ознакомительных целях для восстановления работоспособности легально купленного контента.*
