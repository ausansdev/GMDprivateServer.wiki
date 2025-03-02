### Русский | [English](https://github.com/MegaSa1nt/GMDprivateServer/wiki/Create-GD-clients)

## Создание клиентов Geometry Dash

> [!IMPORTANT]
> ### Что нам понадобится:
> - Нужная вам версия Geometry Dash
> - [notepad++](https://github.com/notepad-plus-plus/notepad-plus-plus/releases) — для изменения файлов на телефоне
> - [hxd](https://mh-nexus.de/en/hxd/) - для изменения файлов для Windows версий
> - [base64.ru](https://base64.ru) или [amp.base64encode.org](https://amp.base64encode.org/) — для конвертации ссылки в base64
> - Знать, какая у вас ссылка на файлы (эндпоинты) приватки

> [!WARNING]
> Сервер, который вы заменяете и сервер, которым вы заменяете, должны иметь **одинаковое** количество символов!
> 
> Изменение количества даже на один приведёт к тому, что ваш клиент не будет работать.

> [!TIP]
> - [**Geometry Dash версии 2.2 и выше**](#geometry-dash-версии-22-и-выше)
> - [**Geometry Dash версии 2.1**](#geometry-dash-версии-21)
> - [**Geometry Dash версии 2.0 и ниже**](#geometry-dash-версии-20-и-ниже)
> - [**Создание клиента для Android**](#создание-клиента-для-android)
> - [**Создание клиента для iOS**](#создание-клиента-для-ios)

> [!NOTE]
> ### Geometry Dash версии 2.2 и выше
> Сервер Geometry Dash — `https://www.boomlings.com/database` — 34 символа<br>
> Base64 — `aHR0cDovL3d3dy5ib29tbGluZ3MuY29tL2RhdGFiYXNl` — 44 символа<br>
> Музыка с библиотек — `https://www.newgrounds.com/audio/download/%i` — 44 символа

**Нам нужно заменить ссылки сервера с оригинальных на наши**

Сначала для Windows:
1. откройте exe файл через hxd.
2. Нажмите Ctrl+F 

<details>
  <summary>Откройте .exe или .so файл вашего сервера в notepad++</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/3b231d8a-e009-4614-9daa-afb42cc87e30" />
</details>

<details>
  <summary>Нажмите Ctrl+F, зайдите в раздел "Замена", вставьте ссылки и нажмите "Заменить всё" справа</summary>
  <p><i>Если внизу написано, что заменено 0 совпадений, проверьте ссылку, которую вы заменяете</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/59e17762-3107-43dc-b075-9973df09c2df" />
</details>

**Теперь заменяем base64 ссылки**

<details>
  <summary>Откройте сайт для конвертации base64 и введите туда свою ссылку</summary>
  <p><i>Если ссылка короче, добавляйте "/" в конец</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/457ae2fb-11b8-47f9-8c73-c3acf9c264a6" />
</details>

<details>
  <summary>Нажмите Ctrl+F, зайдите в раздел "Замена", вставьте ссылки и нажмите "Заменить всё" справа</summary>
  <p><i>Если внизу написано, что заменено 0 совпадений, проверьте ссылку, которую вы заменяете</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/fdaf3414-b7b2-4932-9ffe-bac0783fe66e" />
</details>

**Далее нам нужно заменить ссылку для правильной работы музыки с библиотек**

Ссылка, которой мы заменяем музыку с библиотек — `https://ваш_домен/music/%i`

<details>
  <summary>Нажмите Ctrl+F, зайдите в раздел "Замена", вставьте ссылки и нажмите "Заменить всё" справа</summary>
  <p><i>Если внизу написано, что заменено 0 совпадений, проверьте ссылку, которую вы заменяете</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/69eee80e-ed44-485b-a45f-bcbb11fa5c9c" />
</details>

Если вы делаете клиент на Android или iOS, перейдите по соответствующей ссылке:
- [**Создание клиента для Android**](#создание-клиента-для-android)
- [**Создание клиента для iOS**](#создание-клиента-для-ios)

**Ваш клиент готов!**

> [!NOTE]
> ### Geometry Dash версии 2.1
> Сервер Geometry Dash — `http://www.boomlings.com/database` — 33 символа<br>
> Base64 — `aHR0cDovL3d3dy5ib29tbGluZ3MuY29tL2RhdGFiYXNl` — 44 символа

**Нам нужно заменить ссылки сервера с оригинальных на наши**

<details>
  <summary>Откройте .exe или .so файл вашего сервера в notepad++</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/3b231d8a-e009-4614-9daa-afb42cc87e30" />
</details>

<details>
  <summary>Нажмите Ctrl+F, зайдите в раздел "Замена", вставьте ссылки и нажмите "Заменить всё" справа</summary>
  <p><i>Если внизу написано, что заменено 0 совпадений, проверьте ссылку, которую вы заменяете</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/59e17762-3107-43dc-b075-9973df09c2df" />
</details>

**Теперь заменяем base64 ссылки**

<details>
  <summary>Откройте сайт для конвертации base64 и введите туда свою ссылку</summary>
  <p><i>Если ссылка короче, добавляйте "/" в конец</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/457ae2fb-11b8-47f9-8c73-c3acf9c264a6" />
</details>

<details>
  <summary>Нажмите Ctrl+F, зайдите в раздел "Замена", вставьте ссылки и нажмите "Заменить всё" справа</summary>
  <p><i>Если внизу написано, что заменено 0 совпадений, проверьте ссылку, которую вы заменяете</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/fdaf3414-b7b2-4932-9ffe-bac0783fe66e" />
</details>

Если вы делаете клиент на Android или iOS, перейдите по соответствующей ссылке:
- [**Создание клиента для Android**](#создание-клиента-для-android)
- [**Создание клиента для iOS**](#создание-клиента-для-ios)

**Ваш клиент готов!**

> [!NOTE]
> ### Geometry Dash версии 2.0 и ниже
> Сервер Geometry Dash — `http://www.boomlings.com/database` — 33 символа

**Нам нужно заменить ссылки сервера с оригинальных на наши**

<details>
  <summary>Откройте .exe или .so файл вашего сервера в notepad++</summary>
  <img width="50%" src="https://github.com/user-attachments/assets/3b231d8a-e009-4614-9daa-afb42cc87e30" />
</details>

<details>
  <summary>Нажмите Ctrl+F, зайдите в раздел "Замена", вставьте ссылки и нажмите "Заменить всё" справа</summary>
  <p><i>Если внизу написано, что заменено 0 совпадений, проверьте ссылку, которую вы заменяете</i></p>
  <img width="50%" src="https://github.com/user-attachments/assets/59e17762-3107-43dc-b075-9973df09c2df" />
</details>

Если вы делаете клиент на Android или iOS, перейдите по соответствующей ссылке:
- [**Создание клиента для Android**](#создание-клиента-для-android)
- [**Создание клиента для iOS**](#создание-клиента-для-ios)

**Ваш клиент готов!**

> [!NOTE]
> ### Создание клиента для Android
> Не готово.

> [!NOTE]
> ### Создание клиента для iOS
> Не готово.