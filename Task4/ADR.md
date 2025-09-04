### <a name="_b7urdng99y53"></a>**Название задачи:** ADR2. Архитектура решения по передаче актуальных ставок в кол-центр
### <a name="_hjk0fkfyohdk"></a>**Автор:** Бескровный Ю.В.
### <a name="_uanumrh8zrui"></a>**Дата:** 01.09.2025
### <a name="_3bfxc9a45514"></a>**Функциональные требования**
|**№**|**Действующие лица или системы**|**Use Case**|**Описание**|
| :-: | :- | :- | :- |
<br>
| UC1 | Интернет-банк, внешний SFTP | Выгрузка актуальных ставок за день | 1. АБС формирует пакет с информацией об актуальных ставках на день и отправляет их в очередь Kafka <br> 2. Интернет-банк получает пакет актуальных ставок на текущей день из очереди Kafka <br> 3. Интернет-банк кодирует информацию об актуальных ставках в виде csv файла и сопроводительного манифест-файла <br> 4. На SFTP загружается файл со ставками в отдельную временную директорию, а затем уже манифест-файл <br> 5. По успешности операции, загруженные файлы перемещаются в основную директорию sent |
| UC2 | Внешний SFTP, партнерский call-центр | Загрузка актуальных ставок за день | 1. Система постоянно мониторит входящий каталог sent на наличие новых файлов <br> 2. При обнаружении файлов они сразу же скачиваются и по результату перемещаются в каталог handled, для предотвращения повторной обработки. <br> 3. Для полученных данных проверяется целостность, соответствие схеме данных и логическая целостность. <br> 4. После успешной проверки, данные загружаются в бд партнерского call-центр. |
|||||
### <a name="_u8xz25hbrgql"></a>**Нефункциональные требования**

|**№**|**Требование**|
| :-: | :- |
| 1 | Система работает 24х7 |
| 2 | SLI системы 99% |
| 3 | Мониторинг процесса формирования выгрузки на всех его этапах и алертинг в случае проблем |
| 4 | SFTP корректно настроен с точки зрения безопасности (использование sst ключей, ограничения на права, whitelist ip, etc) |
| 5 | Процесс выгрузки данных включает в себя прозрачность через интеграцию систем мониторинга |
| 6 | Процесс загрузки данных должен быть идемпотентым, для исключения проблем с повторной обработкой файлов |
| 7 | Для обеспечения аудита, файлы на SFTP хранятся в течении 90 дней |

|||
### <a name="_qmphm5d6rvi3"></a>**Решение**
С диаграммой контекста можно ознакомиться [тут](https://www.planttext.com?text=lLLDJrD15Ds_Np5sOqc4Rbov8ZH-97w4K5cJQJl02--ZcJTLYJ4f3nMIQb0s6ZV6XN5R2gMFGijVcFb7dZj3QriWncZSlBpUcNlFkUVS-pgVA2vLFGmyvQj0i9p-g5kwhtju-sPI-twaMwPXqboEBIUYo1F1gZvVappqF1NNc8fPELOg3X6MegByEFAy6tvK2UfLKPS1MrUgbjmf52H_FhVcg_LwkPu8MOaZ9I8rLud3mf9VuR8QF_55JGI5uktPnO17QldneqB84oKaGYl5EAp54MNKYAwtA6GIH_aA3u8YeaAMQg9oYsZhSzqnRtK6ygSwCricPRgd1_XnEejuH_TDQXgwbVkZsqoteKN7xD9J7-e1G-P07q6QFJntKA67cZEUjn3NeogNctdT8eHFgDp3hIRgDFM9gqv5jqs3wGCdDsMobnvZHSZ2_KZ8V1X7legb7wqvdfOReC_0nMmXSG1QFPqnCWWr-a1umr3xW9dtGDm2lrEp3VDWe-qmexnH6TCa0UvBlieZJhmPAsr2xJ2_mAEDakBKX2BipqGNhJUi0Edia7JkgaD0jFG9gNW4-3rB235YSWmERPkQqK6F17S2ur8R54OCU3bnRuJmGRVjZJFRIgQxI6zGXciRqRrVEY8Cj9uDZdTxOVU_gZNZlHepklnxdwySG6UvwtJbxWirDirKSNyqSDcmtcG9szANlndM2VHaLTLAGZwx2hrqx-aYUKj6j-bfiRyJcFKpPUOr6G-Zcn0B12328V2seJ6me5es6ebnSYTkGgWEZNHA8-talKadvoIxmz0TSg6D3hgKvos9uDBwJmhubQI1_ZkaZ2rWFKffAt3mxc9dhAyji1hWkqT24T6ELOpcWyxEQ448S6mofzTaVzJnCJ8wj09TcXqKjclQ9r-cXluYQljsi-DeJkBZOe5gwNFI2SAvFIA84NSBSGrtOlV3MjVHNVQGhsxmOJ-JJKnDmAI58uSjSVBuafZEPM8v68xZqFhhgPLA3y1cqirfAhHS_usADo-YAlvaVW80)
С диаграммой контейнеров можно ознакомиться [тут](https://www.planttext.com?text=lLRBRjD05Fq2_yEG3K4YpOOLgwef28bMj0JMrIIPqgYE4_bHg11I7WIGYbJ41iG6LGA9PP8cJUgyVc7yHvmxJbpRTGK5nCQQtF6zvznp7ywgPNFJTYgwfjqe6qNTAGcsPzirwsusQ_BdAy_AzfvJS2nX5gk6BGnxfLYjP6iwDyWfOzablLp8vkvajiZqT7CZM-6MBKoOTdBLIgrga4zD0Mm9qweQwIBNzHoimipNHF4sIyaJEPS3xuqSoOuSov7Ny9fCkdA67-CCx0CvzPfUNNPIrtgRoPwSujLtz9IdSiRWEPDzh-uTu_aM4Lp4lALfEUJ6ouOmTzQgZb7Yvc6wm8tzvGz2_GGq5vv7Y7qaptr40cfvTOP8E0AghW2R6Td5wrCAp-G9RkX7NtRWtqpTOYyPqnWBGDDb4iCGzXem2Ulp5T5IIPTU0vVdf45VZhrZ1bfTsCPUIvw1Lq-vZkZ29RbyUV1I3uaJYKMDrWiH6klSvWLk2KByJcAg80g4ZbDeC00K8_MH5ydG84iF5wT8ioM7m71XOCfxYES0je6AG1fICfjvbj_UK4GU2pscmrLqJkJCQ_kKK4T8a5LbHS8eQOSCrsL9L9Oyj6XfUC7A7wAXAuJy0OuatOHYGSeX9AcJb3uQh51vMNcO0UOg8mwgJo71PD75_ofMl8W1uT-h84q6DKoR1WCq9hvvqKgTNv2SqI34IP8nJD8lzIEJ5tKHb3gaQoBZRpHIgiGD5NZ1Ac1-KR9m_jkES4HQ7E2uvbWKvuSV9-JhjSEJWjG6iHTW6Z5bFyEMQCK4fri2VyXtztbIEc7qZq6VdILtfkmojLVGcRJDlFTBXdFIURdCe7xxYY49etsDJy78NmPK-wu_TAfoVylZbQPTh4a2_X9UXObx6piFz7s9Tkwzi4CV0QLJiAT7ozKQ3P5QmlpnZe-WMxjsBI_CWoJq_FqdMxHKQSFsw9cAJv3tcZOkL3f2RqINYUitID1XONBduMhCeAQBJb9gtgIRENMPZu6IuDX31aFoqwZiyQzcLC2BqWyM0HBBwUz1i5AhUKvgzU51Yj5eqzs4HkfodyKKYwOSA4AZgZIv1Ewh4kkcXJ6P1Wru_W7OHBEFKw7lyd-ZecchmYZXpynF)

Также опишите, какой логикой вы руководствовались в ходе принятия решений и выбора технологий. Не забывайте, что необходимо учесть все функциональные и нефункциональные требования.
Система построена на основных компонентах, которые уже присутствуют в банке, т.к. kafka уже будет добавляться в рамках ADR #1. Для обеспечения наблюдаемость на всех шагах работы выгрузки, в систему добавлена grafana. На диаграммах эта система не связана стрелками с остальными компонентами, чтобы избежать шума, но связь имеется.

### <a name="_bjrr7veeh80c"></a>**Альтернативы**
Наилучшей альтернативой выгрузке через SFTP вижу взаимодействие через API вызовы, либо же через webhook выгрузку. В таком случае упростится сам механизм взаимодействия, но в таком случае появятся новые security риски.

**Недостатки, ограничения, риски**

Основные недостатки решения связаны с механикой работы с SFTP.
1. В случае плохой или недостаточной настройки сервера есть большие риски потерять продуктово значимые данные компании.
2. Для корректной работы системы, хорошо бы еще добавить слой шифрования в файлы для того, чтобы затруднить обработку файлов в случае утечки. Потому необходим механизм обмена и актуализации ключей доступа между банком и внешним подрядчиком.

Помимо этого, могут быть проблемы с выгрузкой данных из АБС или их обработкой в интернет-банке. Этот риск митигируется через внедрение системы мониторинга.