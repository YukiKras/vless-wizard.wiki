# Скачивание
Скачать установщик Vless Wizard можно по следующей ссылке: https://github.com/YukiKras/vless-wizard/releases/latest/download/VlessWizard_Setup.exe

# Установка
Для установки Vless Wizard следуйте указаниям его установщика.

<img width="499" height="388" alt="VlessWizard_Setup_zDTrxiXmgi" src="https://github.com/user-attachments/assets/b35734e4-86d8-48ef-8f50-f3f1571a0508" />

<img width="499" height="388" alt="VlessWizard_Setup_5ydmlvQUEI" src="https://github.com/user-attachments/assets/4adb7095-fe78-4a1a-b819-8eb0e38404ce" />

<img width="499" height="388" alt="VlessWizard_Setup_K2XaADxGnz" src="https://github.com/user-attachments/assets/93e600fc-a15a-4f2f-ad38-c973a1797dc5" />

<img width="499" height="388" alt="VlessWizard_Setup_f2azbu2DWZ" src="https://github.com/user-attachments/assets/55d35c47-bee0-42ed-adec-8e93ac978e4c" />

<img width="499" height="388" alt="VlessWizard_Setup_nT2RH0VViA" src="https://github.com/user-attachments/assets/3692e462-0117-4ee5-9d3e-279848e4c226" />

# Ввод необходимых данных доступа
Дальнейшая настройка сервера будет показана на примере хостинга [Aéza](https://aeza.net/)

На первом шаге скопируйте и вставьте данные для подключения к серверу по SSH, в случае [Aéza](https://aeza.net/) их можно взять из страницы услуги.

<img width="1120" height="915" alt="main_94WjiqOfZR" src="https://github.com/user-attachments/assets/30651074-a7b4-42de-ac6e-160d5d206620" />

Далее если отсутствует 3x-ui панель она будет предложен её установить, нужно согласиться

<img width="558" height="582" alt="main_jIRkrvKyXp" src="https://github.com/user-attachments/assets/8930d547-0042-4098-a546-1f6730d63bca" />

<img width="502" height="532" alt="main_cJKIWJkyRh" src="https://github.com/user-attachments/assets/0667b6bc-2b20-4c60-8313-6dc98d8ee00a" />

После установки вы можете сохранить себе данные для входа в 3x-ui панель после чего нажмите на "Next"
<img width="502" height="532" alt="main_0vtfGrHQ19" src="https://github.com/user-attachments/assets/a4c5b295-1006-49cb-9ff8-009c6b5754dd" />

Далее вам необходимо будет ввести данные доступа к 3x-ui панели, если она у вас уже установлена, то узнать в случае [Aéza](https://aeza.net/) данные доступа можно следуя [этой инструкции](https://wiki.aeza.net/aezawiki/razvertyvanie-proksi-protokola-vless-s-pomoshyu-3x-ui#id-2.-vkhod-v-panel-3x-ui-i-sozdanie-klyucha-polzovatelya), после ввода данных доступа к 3x-ui панели нужно нажать на "Next"
Если установка 3x-ui панели была осуществлена только что утилитой, то они будут уже введены, вам достаточно будет нажать на "Next"

<img width="502" height="532" alt="main_IjFaDAYJdx" src="https://github.com/user-attachments/assets/8643e8f8-ff69-42a5-984c-1798573b5b2d" />

Далее при желании вы можете сохранить резервную копию настроек 3x-ui

<img width="558" height="582" alt="изображение" src="https://github.com/user-attachments/assets/67927163-2163-4886-b26b-0900d3cdd21f" />

# Настройка Vless
Если вы ввели всё верно, то вам достаточно будет тут нажать на "Настроить (VPN) Vless"

<img width="502" height="532" alt="main_O6MVP0UVhE" src="https://github.com/user-attachments/assets/25c2f132-9737-4a6a-b48a-9e66f9c62cc5" />

После чего вы сможете скопировать Vless ключ в буфер обмена и настроить его в прокси клиенте следуя например [этой инструкции](https://wiki.yukikras.net/ru/nastroikavpn)

<img width="502" height="532" alt="main_zSPPRSdrwd" src="https://github.com/user-attachments/assets/c4fbea37-5b02-4a40-b85e-3c3cf5cc78c9" />

Если у вас он не заработал, то нажмите на "Перенастроить (VPN) Vless" и скопируйте и проверьте Vless ключ снова
<img width="502" height="532" alt="main_gt9UuvYR8r" src="https://github.com/user-attachments/assets/f4b3ae7c-6fb4-4d57-baac-01c022a8a329" />

# Часто задаваемы вопросы (FAQ)

## Ошибка API, что делать?

Что она означает?
Разработчик 3x-ui довольно часто меняет API, утилита на данный момент умеет работать лишь с некоторыми версиями 3x-ui
 
При появлении данной ошибки:

<img width="484" height="227" alt="изображение" src="https://github.com/user-attachments/assets/b7d14861-7dde-494f-b2cb-8da4d47aa711" />

Вам нужно нажать на "Yes"

<img width="484" height="227" alt="main_4QVXMQukIx" src="https://github.com/user-attachments/assets/2e7922e6-073f-4a11-897c-d680a3263cef" />

И согласиться на переустановку 3x-ui панели нажатием на кнопку "Yes"

<img width="502" height="532" alt="main_semEYxUzUH" src="https://github.com/user-attachments/assets/55be80b2-1bf1-4ef3-8c11-7bde2233ffe0" />

После чего она будет переустановлена и вы сможете продолжить её настройку