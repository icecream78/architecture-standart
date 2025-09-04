### <a name="_b7urdng99y53"></a>**Название задачи:** ADR1. Концептуальная архитектура MVP решения по открытию демозитов
### <a name="_hjk0fkfyohdk"></a>**Автор:** Бескровный Ю.В.
### <a name="_uanumrh8zrui"></a>**Дата:** 31.08.2025
### <a name="_3bfxc9a45514"></a>**Функциональные требования**

|**№**|**Действующие лица или системы**|**Use Case**|**Описание**|**Комментарий**|
| :-: | :- | :- | :- | :- |
| UC1 | Пользователь, интернет-банк, менеджер фронт. офиса | Регистрация | 1. Пользователь переходит на интернет-банк и его данных нет в бд платформы <br> 2. Пользователь оставляет заявку на верификацию <br> 3. В системе создается заявка на верификацию, которую обрабатывает фронт-менеджер при очном взаимодействии с клиентом <br> 4. По результату верификации пользователя, в системе создается учетная запись пользователя и выдается вместе с временным паролем | Объединяем требования F1-F3 в один UC |
| UC2 | Пользователь, интернет-банк | Авторизация | 1. Пользователь заходит в интернет-банк по своим credentials <br> 2. В случае, если данные пользователя нашли, то авторизуем его и переносим а главную страницу | Требование F3 |
| UC3 | Пользователь, интернет-банк | Работа со вкладами | 1. Пользователь может ознакомиться с процентами на новые депозиты, а в случае авторизованности еще узнать и персонализированные ставки | Требования F4, F8, F11, F12 |
| UC4 | Пользователь, интернет-банк, менеджеры бек-офиса | Работа со вкладами (неавторизованный) | 1. Пользователь оставляет заявку на открытие нового депозита с указанием необходимых данных <br> 2. Создается заявка на открытие вклада <br> 3. Менеджеры отсматривают входящие заявки клиентов и обрабатывают их | Требования F5, F6 |
| UC5 | Пользователь, интернет-банк, менеджеры бек-офиса | Работа со вкладами (авторизованный) | 1. Пользователь указывает желаемую сумму для открытия депозита <br> 2. Создается заявка на менеджера бек-офиса, который ее обрабатывает и одобряет <br> 3. По результату, пользователю приходит СМС с результатом работы, а также код для подтверждения операции по открытию депозита, в случае успешного одобрения | Требования F5, F6, F7 |
|||||
### <a name="_u8xz25hbrgql"></a>**Нефункциональные требования**
Опишите здесь нефункциональные требования и архитектурно значимые требования.

|**№**|**Требование**|
| :-: | :- |
| 1 | SLO API составляет 99,9% |
| 2 | Платформа работает в режиме 24х7 |
| 3 | Система работает в режиме multi DС |
| 4 | Имеется рабочая автоматика по переключению трафика между DC |
| 5 | Время ответа основных ручек не более 100мс |
| 6 | Все БД платформы могут горизонтально масштабироваться |
| 7 | Внедрено шифрование трафика между платформой и устройством пользователя |
| 8 | Внедрена строгая политика авторизации при работе с перс. данными |
| 9 | Любые операции в АБС имеют логгирование для дальнейшего аудита |
| 10 | Основными БД для системы являются MS SQL и Oracle, а также другие совместимые с ним решения |
| 11 | Для асинхронного взаимодействия в платформе используется Kafka как целевое и масштабируемое решение |
| 12 | Система оформления депозитов реализована на базе микросервисов |
|||
### <a name="_qmphm5d6rvi3"></a>**Решение**
С диаграммой контекста можно ознакомиться [тут](https://www.planttext.com?text=jLLDJzj04BtdLsnz2bB1bvvwGaLLBqsBY3YZZRC42tz4zaQKMmYehKJLj9nGLLNY7pWXfYOavY_C_gFEh3Sa1BSSsag9j1dFllVcpOop7aiUoOxlLQGhFS4i-0e9J66CfmlLq-SH9AghUfR5jcEnmMF1cYvlHTolL6JOPZ9aZL3AqCTm91pfXa6byiGD7A_J59t8OtjIjkFdjXtnWxMMA_SwZKui8YSCf0ZacXFwzfRhyAWPld55MtZsnhFLJOy7ShlsslPvB4M4ePsDq6-70TreazpAfeZYCAWIr5CK-mrk88CKfgh7O53K08drXqShCuZT2AMytTrr7L7Z0MyLWD_f1dv7S0MfwZ9rehgG4yWgvEe4CdLay2_W5ZFU8qT2JEg8U6uXPvW-mAmRTOmO6GmrTQO-C-I_auH9GqQVcRAKLP7W0vxpbRd81dVs7zM862cC_xS-55K_nBRurHSysAzB7ZHnXeZfN5z09QIAZ39thBA7f0-kISi89VH_fwR_G0to6m4xBz_9QX1A5ttXD7Ylk1G7_B2ecgY6LE-iMhn-Yx44esGp4WsrUJbCa86ipE3Q-flBs3hCfl5YzLfzPUuKRyJ5YT2_m51NCi75wk6rdyX3irMKFCLeVsutXj6LiGxYGRSFwIQckVyA2ptT4fvPf-M-6X849eA4PadrRVoPmcM1GiwOiBOfH_W9cKQRSwHV94ConhWvmfja5AcbPnDR6pp6zyofBYDza8CAIM3PiixDjU1CToxJ2q1wkjYeb8Pigat9KN1-Vw8IMzDCzBEaI5uGepujIJ52IXPoKSSFFHe3nEW_W2ojpzR3DT1vXGgqC9-PLumT6WMPQTNEbjlQaqihU6_CpjGfN6e3hcPrKVFw6YeZHvAIJTVHHyHYearOnKQeZsPT2z6csPgYlDd6mGMnPJjCBsuzryLVq8AokprKnxHc2BSkWYR-A_m2).
С диаграммой контейнеров можно ознакомиться [тут](https://www.planttext.com?text=pLTTRnD757tthvZwAP4A-zAdFb52lrGY0eRdQ6nld1NhNMkzXgAgakCGe0Kr55LgrI9Kf5Rge-F4O9na_HTc_r7FlJExtlLk7Ag2X98ew_7EFMVkFVTZBdL36OIzjbi9dT2rHLNzh8RgL4tnz38UyFEH6iRzU52jYbjTUqrsRT5qP2kGRR5Iink-rnIkl6S7gvLAw7T4w8kw7uP-6sy5TYDqVAzI-SZn6cwlQOljCEnqFxMiGDwzs7B2xLwzrxK360bjBxpOyDjMnvKU4RhG3PkkKxVMFhcmGKktrgzQRTaDxG1Bcsj-k-DxjAT3v2iRTj3rlHKozZ6e_wwErKIDrMay4Ef0dqWDgqk-MarCR0KWSsrhosdOwzAJBMtmEUt0tv5wfSPnNyJtuxwAoCW55SNtrIJUCVPVgXdUU02C8I75EuGpKv70wmTuwpZUXOs96Z7q9Fv903-bX9T6WduJPcEn0e27U8vMvoJhid7xN8wmCLRJzyqFf2fhS9bqF3lOlEptlAOCxe6XTplvGB2_yMxG8ehaDMD056IsAhwh296QN96TJbSV3mJ1upX-Gjw0PzGCvh203w_ux21fqK7L6zXP23RMfsVkOW-mvTTqGZ01LtpU9ojVkBqGiiD1ixHQChJlIZhRPnjV2_E9GL_0ZtsGE20pyMFsv9YyF0A7CVtR0yXHl1__mDXVtRov8G0yP6OH8lAOx7pZUwq5J5dlhhaEL4ymVp84QMDCLa-0iKC1uiUi4DHGgAV8wvT5_H_H6UaVeGuG-HczFAKL2iafs9zmkDFzLsoti-qmhnmr1naSU7Pu6N5V5kzgsPT9p592vLBSBqZH-CVKWYlr78qhCfHrb2j2_9iZGaO6sSF1R-GeWkEOmFQ9NjP4J1mZYgD8MEf4Mg-9slMhImcioSPs4Tseu11M-z30Gws_7ASYE27Ui9jEbm5lsEw2myywzrF03GW9A50OvtsK1KfHhJo5I1WrFZ3U7iPxzFwOC-Kr7OK309343SjPfSxubOJEXUU9K9CaytPPnoOPsKM4bt6IXZ_NIGaP_DRkeLkqLpm_T50f9NKYlQJB8CblH3oIyeSJpTZSYEikn3VY98gGKCU6t9lg_zcCMawdHRyHjVNQQa4yMQflfzuIy25Izcpk6TbIlCgSSnQBNyu7NeX0hdBDVMz42MfKPoUifhwkkmI0rVrvWubO3LDUn0CtB1penBIpTsLhCHGfuNTGHSW_Iqb6a4Q192rcIMfzNmjamxNJ-6NyMihuBw2Tac5O8iEBMLy8cF70zPxTirViEtYytEjgpK_1br9VEpL-f4rdpCLxtBVarcsPzwUsvlgjbkErZBr_IhQd3gFcV8YVh9ickZ7CT4lZIlOcY_TzwHmYUqqdp0uYpm2rYshHvwpGQSdUfXbXbyOcpO4t5W4NfnDpg9eTtC4qHjD0BwIDMAyM9AEFDU7-HlcJrhaS2khTdk2e7L6AxR10HhePcytnZpJQyU34IwQCpk340PUNnQfwRfSl980vs9dopnCRfuShAJABFYen_STyyrliD19wXkC-v4x4HnxYP4TCZiL-mCxWc1MJ9MyervAMc874j87DpxyDSxNpotGQ984Xbe-Cj3Z2oti5KkivXYlCqKHINs6IeRUaVyVx5eltK9U6kMgiP7w49gWVufQomnAXj9qQy7m7XtmivZD5czNd71VU0JFs7bEQZxqV4hUKrU8O-e5mrA4jkrhcHlfdh9K9tzU8KXzIv9k3JZHAaIW_0myjHZhXxymr8yE7z9nZO_nLSd_C4Nd1eyC1pLu5cwLdjEPpcA51oPCuC9qFaE56J7Eqt6WmlzGmobGtJReTelsP3Cbio3OeL0Dro2vxRUe1LKXy7Eehesum-Q5MBxvDc0tllBwoyFDRNvGMf7T9W8ey-JJUCrNOJCl6AvitdDPskC0lvzgvVrubIg6CsEVOJ8HkneMhFg-U4tsyQANtro4F1gDK1UPaKzEZpdPjXcp9L4eNrrGBn2abbfRIU9UcQcFjlC4sATZ_nUubsslsskw_)

В рамках диаграммы контейнеров описан ряд компонентов, необходимых для выполнения поставленной задачи. Что стоит явно подсветить - для выполнения нефункционального требования 5 понадобилось внедрить решение на базе redis, для кеширования.

### <a name="_bjrr7veeh80c"></a>**Альтернативы**
Для хранения логов лучше бы выбрать решение по типу clickhouse из-за его возможностей хорошо сжимать данные и достаточно быстро работать.

**Недостатки, ограничения, риски**

Подробно опишите здесь недостатки, ограничения и риски выбранного решения.
Основные риски системы кроются в несовместимости основной платформы АБС и кафки. Для решения проблемы можно поискать минимально поддерживаемую версию решения. Если этого сделать не удастся, то необходимо поставить фасад перед ним, в виде отдельного сервиса. Этот фасад будет принимать данные в http-вызове и перекладывать в виде события.
Помимо этого в платформу вносится новая технология - redis, однако она достаточно проста для основения, и платформа уже имеет возможность развертывания отдельных решений.
